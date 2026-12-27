# Testing

Correctness for a filesystem is not "Explorer shows a file". The strategy is:

1. deterministic unit tests for primitives and parsers,
2. a formatter ↔ reader round-trip on freshly created images,
3. corruption tests that require errors, not crashes,
4. **Linux oracles** for both directions:
   - Linux-created images must be read correctly on Windows,
   - Windows-formatted images must pass `xfs_repair -n` and mount on Linux,
5. differential checks against `xfs_db`.

## Local tests (Linux)

The core, formatter, writer, recovery engine and test harness are portable.
The Linux build intentionally omits the Windows CLI and WinFsp adapter:

```bash
cmake -S . -B build -G Ninja -DCMAKE_CXX_COMPILER=clang++ \
  -DXFSWIN_BUILD_TESTS=ON -DXFSWIN_BUILD_WINFSP=OFF \
  -DXFSWIN_WARNINGS_AS_ERRORS=ON
cmake --build build -j "$(nproc)"
ctest --test-dir build --output-on-failure
```

This is also the configuration used by the Linux GCC/Clang and sanitizer CI
jobs.

## Local tests (Windows)

```powershell
$cmake = 'D:\SDK\CMake\cmake-4.4.4-windows-x86_64\bin\cmake.exe'
& $cmake -S . -B build -DXFSWIN_BUILD_TESTS=ON
& $cmake --build build --config RelWithDebInfo
& .\build\tests\RelWithDebInfo\xfs_tests.exe
# or: ctest --test-dir build -C RelWithDebInfo --output-on-failure
```

Covered today:

- CRC32c known vector and XFS checksum round-trip; the known vector runs on
  both the Windows SSE4.2 path and the portable software path used by the
  Linux build
- endian helpers
- extent record encode/decode and edge values
- directory name hash basics
- deterministic Windows name mapping round-trips (reserved names, `%`,
  trailing dot/space, Unicode)
- synthetic file reads across extents, holes and unwritten extents
- synthetic bmbt (extent B+tree) read
- directory formats: shortform, single-block, leaf (LEAF1) and node (da btree)
  listing + lookup\n- inline and remote symlink targets (including header CRC/owner/blkno checks)
- formatter → mount → info → check → root directory round-trip
- geometry scaling (300 MiB and 1.2 GiB images) and too-small rejection
- corruption detection: superblock magic/CRC, root inode magic, AGF CRC,
  bnobt magic, inobt record count, unknown log content (with and without
  `--force-unsafe-ro`)

Additionally, `tests/tools/xfs_probe.py` is an independent Python
implementation of the structural checks (its own CRC32c and layout parsing).
Generate an image with `xfswin mkimage` + `xfswin format` and run:

```powershell
python tests\tools\xfs_probe.py build\smoke.img
```

It must print `ALL STRUCTURAL CHECKS PASSED`. This catches bugs where the C++
reader and writer share a wrong assumption.

## Read-write tests (RW-0 data, RW-1 transactions, RW-2 allocator, RW-3 namespace, RW-4 complex namespace)

The write path is the same core code for the CLI and for WinFsp, so it is
tested in layers. RW-1 added the journal, so the layers now include a log
format oracle and a crash matrix that Linux replays. RW-2 adds the allocator
and the extent map, RW-3 the inode allocator and the namespace, RW-4 atomic
rename, hard links and symlinks; every layer below runs on them as well.

### 1. Unit and integration tests (no driver, no Linux)

`xfs_tests` covers the range rules (holes, unwritten extents, EOF, immutable
and append-only inodes, extent splits), the round trip through a real image,
cache invalidation, the mount policy and the crash-injection configuration
(`tests/unit/write_tests.cpp`). RW-1 added `tests/unit/journal_tests.cpp`:

- the record layout (header fields, op chain, cycle stamping, CRC) checked
  against a second, independent CRC computation in the test,
- rejected records (too large, bad block/cycle, empty),
- the write position a clean log establishes (`ReadLogPosition`),
- the clean unmount record closing a dirty log,
- `SetFileTimes`: only the core fields it owns change, the CRC stays valid and
  the inode LSN equals the newest log record's LSN,
- write-ahead ordering observed through a recording device: file data, then
  log header, log data, flush, then the inode, then flush.

RW-2 adds `tests/unit/rw2_tests.cpp`, all against the real fixture image and a
fresh remount afterwards:

- append one block, a multi-block append, a sparse extension (the gap must be
  a hole and free-block accounting must only change for the written blocks);
- writing into a hole inside the file without changing the size;
- truncate shrink (blocks return to the allocator), truncate grow (no
  allocation, zeros), truncate to zero (`nextents`/`nblocks` = 0), and the
  zeroing of the partially kept last block (a later extension can only see
  zeros);
- reuse: truncating the file frees its extent, and the next allocation is
  carved out of the merged free extent;
- the extent map converting to btree format at 22 extents and back to extents
  format when the truncate drops below the fork capacity, with `di_nblocks`
  counting data *and* bmbt blocks;
- the allocator counters after mixed allocate/free operations.

RW-3 adds `tests/unit/rw3_tests.cpp`, also against the real fixture image with
a fresh remount and the built-in consistency check after every scenario:

- the inode allocator itself: first free inode, allocation order, freeing and
  reuse, a new chunk allocated in transaction, a fully freed chunk removed with
  its blocks returned, the unlinked buckets, and the chunk layout (aligned run,
  full inobt record, `agi_newino`);
- `CreateRegularFile`/`Mkdir` and the counters they move (parent nlink for
  mkdir), `Unlink` freeing the data blocks *and* the inode,
  `RemoveEmptyDirectory`, and the open-but-unlinked deferral
  (`defer_inode_free` then `FreeUnlinkedInode`);
- a directory growing through all four formats (640 creates with 8-byte names,
  then half of them removed) and an `rmdir` of a grown directory returning its
  leaf/free blocks;
- inode reuse after a delete without stale data (the new file has a higher
  generation and size 0) and the refusals (non-empty rmdir, invalid names,
  duplicate names, directories in `unlink`, files in `rmdir`).

RW-4 adds `tests/unit/rw4_tests.cpp`, again against the real fixture image and
with the built-in consistency check after every scenario:

- same-directory and cross-directory file rename: the inode, size, blocks and
  link count are unchanged, the old name is gone, the new one resolves;
- same-parent and cross-parent directory moves: the moved directory's `..`,
  the parent link counts (`A -= 1`, `B += 1` for a free target name) and the
  descendant entries;
- rename replace: the target inode reaches nlink 0 and appears in the AGI
  unlinked bucket; the deferred variant keeps it readable and frees it with
  `FreeUnlinkedInode`; a target with another hard link only drops one link; a
  replaced empty directory loses both links;
- the refusals: a directory into its own subtree (`kWouldCycle`), a non-empty
  target directory, file ↔ directory mismatches, occupied targets without
  replace, invalid names, and both no-op cases (same path, two names of one
  inode);
- hard links: nlink 1 → 2 → 3, unlinking one name at a time, the last unlink
  freeing the inode, cross-directory links, linking a directory refused and a
  duplicate name refused;
- symlinks: an inline target (LOCAL, `di_nblocks = 0`), a remote target
  (EXTENTS, one block, exact `readlink`), the target limits (empty, 1023,
  1024, embedded NUL), unlink freeing the remote block, and rename over a
  symlink never following its target;
- replace in a grown directory: 200 entries (leaf) and 640 entries (node),
  with a rename-replace inside them and the exact listing afterwards;
- `rmdir` of a nested directory repointing the *child's* `..` at the root
  (`xfs_dir_remove_child`) while the parent's `..` stays untouched.

Every one of these images is also checked by `xfswin check`, which now also
recomputes `di_nblocks` from the extent map and the bmbt blocks, and verifies
`agf_btreeblks` against the number of non-root free-space btree blocks.

The images come from `tests/support/fixture_image.cpp`, which builds a
*consistent* filesystem with one allocated file on top of the real formatter:

```powershell
build\tests\RelWithDebInfo\xfs_tests.exe --make-fixture C:\temp\fixture.img
python tests\tools\fixture_probe.py C:\temp\fixture.img
python tests\tools\log_probe.py C:\temp\fixture.img --expect clean
```

The fixture is verified by an independent Python probe, and in CI by Linux
`xfs_repair -n`, `xfs_db` and a loop mount
(`tests/scripts/verify_fixture_linux.sh`) - the unit tests are only meaningful
if the image they use is a real XFS filesystem.

`tests/tools/log_probe.py` is the log oracle: it reimplements the record
format from the kernel specification (magic/version/cycle/uuid, `h_lsn`,
`h_len`, cycle stamping, the CRC over header plus stamped data, the op chain,
the `xfs_inode_log_format`/`xfs_log_dinode` payloads, buffer items, cleared
space) and also reads logs that the kernel itself wrote, which is checked in
CI against the Linux-populated and golden images.

### 2. CLI write path

```powershell
xfswin pwrite test.img /hello.bin 4096 --rw --from=overlay.bin
xfswin extend test.img /hello.bin 45000 --rw
xfswin truncate test.img /hello.bin 20000 --rw
xfswin create test.img /new.bin --rw --mode=0644
xfswin mkdir test.img /newdir --rw
xfswin rename test.img /new.bin /renamed.bin --rw
xfswin link test.img /renamed.bin /second --rw
xfswin symlink test.img ../target /link --rw
xfswin unlink test.img /new.bin --rw
xfswin rmdir test.img /newdir --rw
xfswin check test.img
python tests\tools\rw2_probe.py test.img --inode 67
python tests\tools\rw3_probe.py test.img
python tests\tools\rw4_probe.py test.img --model model.json
```

`pwrite`, `extend` and `truncate` perform the same core mutations the WinFsp
callbacks do (image files need `--rw`; a real device additionally
needs `--device-write-qualification` and the device-class opt-in, then the
raw-device policy applies), so CI can verify writes against Linux oracles
without the WinFsp driver. `pwrite` supports growth now;
`extend` writes the deterministic pattern `((offset * 131) + 7) & 0xFF` (or a
`--fill=0xNN` constant) past EOF; `truncate` is `SetFileSize`. `create`,
`mkdir`, `unlink` and `rmdir` are the RW-3 namespace mutations
(`CreateRegularFile`, `Mkdir`, `Unlink`, `RemoveEmptyDirectory`); `rename`,
`link` and `symlink` are the RW-4 primitives (`Rename`, `Link`,
`CreateSymlink`) with the same opt-in flag. `rename` replaces an existing
target only with `--replace`.

`tests/tools/rw3_probe.py` is the independent structural oracle for RW-3: it
parses the inobt and the AGI from the raw image, cross-checks their counters
against each other and the superblock, walks all four directory formats
(data/leaf/free blocks, bestfree tables, the da btree keys and the leaf chain)
and - with `--expect <spec.json>` - verifies an exact name/type/size listing.
It shares no code with the C++ writer.

`tests/tools/rw4_probe.py` builds on it with the RW-4 invariants: every
allocated inode's symlink representation (LOCAL target bytes, remote
`xfs_dsymlink_hdr` fields, per-extent chunking and CRC), a namespace walk from
the root that re-derives each directory's `..`, `di_nlink = 2 + subdirectories`
and each file/symlink's `di_nlink = number of names`, the AGI unlinked lists
(unreachable inodes must be on them), and - with `--model model.json` - exact
paths, inode numbers, link counts, sizes, symlink targets, directory listings
and directory formats (shortform/block/leaf/node).

### 3. WinFsp read-write mount

Without a driver, `xfswin selftest <image> --rw` drives the real
callbacks (open, write, flush, re-open, read back), then writes past EOF,
shrinks the file, grows it sparsely and shrinks it again, verifying the size and
the data through a fresh node; RW-3 extends it with create + write + re-open,
mkdir with enumeration, the non-empty rmdir refusal, delete-on-close with reads
on the unlinked inode after `Cleanup`, rmdir and name reuse. RW-4 adds the
`Rename` callback (same directory, then replace over a target with an open
handle: the old handle still reads the old inode, the new path serves the moved
inode, the last `Close` frees the old one), a hard link through the core API
with a write through one name read through the other, and a symlink created by
the core, read through the adapter, then deleted through
`SetDelete`/`Cleanup`/`Close`. With a driver,
`tests/scripts/verify_mount_rw_windows.ps1` mounts the image read-write,
overwrites bytes in a file through WinFsp, verifies the read-back, asserts that
symlink creation and writes to 0444 files are refused (create, delete, mkdir
and rename are exercised by the adapter self-test and the RW-3/RW-4 CLI
images), exercises growth, append handles and `SetEndOfFile` shrink/grow on an
existing file, then writes a second overlay through `xfswin pwrite` and runs
`xfswin check`.

### 4. Linux interoperability round trip (CI)

```text
Windows  format an image (read-write safe profile)
Linux    populate it with deterministic files (tests/tools/rw_content.py)
Windows  mount --rw, overwrite bytes in two files
Linux    sudo tests/scripts/verify_rw_linux.sh modified.img rw.img recipe overlay
```

The last step requires, in this order: `xfs_repair -n` clean, both modified
files equal to the content regenerated from `rw_content.py` with the overlays
applied, every other file byte-identical to the pristine image, identical
directory trees and a clean log. "Explorer shows the file" is not evidence;
this is.

### 5. Crash injection

```powershell
$env:XFSWIN_CRASH_AT = 'before_data_write'
xfswin pwrite image.img /hello.bin 0 --rw --text=x
# process terminates with exit code 0x58435348, no clean unmount
```

`:<hit>` selects which occurrence crashes (`after_metadata_write:3`). Point
names are stable and listed by `xfs::ParseCrashPoint`. RW-1 turns this into a
matrix over every point of one write:

```powershell
pwsh -File tests/scripts/verify_crash_windows.ps1 `
  -Exe build\src\RelWithDebInfo\xfswin.exe `
  -Tests build\tests\RelWithDebInfo\xfs_tests.exe -WorkDir out\crash
```

For each point the script copies the fixture image, runs the write with that
point armed and checks the *pre-replay* state with
`tests/tools/rw_crash_check.py`:

- the log has at most one torn record and it is the newest,
- the inode is never torn (magic, version, CRC),
- if the inode changed, a complete log record with the same LSN *and* the same
  timestamps describes it (write-ahead violation otherwise),
- the file data is old or new.

On Linux, `tests/scripts/verify_crash_linux.sh` mounts every image (so the
kernel replays the log) and requires the window contract:

| crash point | timestamps | data |
|---|---|---|
| `before_data_write` | old | old |
| `after_data_write`, `before_log_write`, `mid_log_record` | old | new |
| `after_log_commit`, `before_metadata_write`, `after_metadata_write`, `before/after_device_flush` | **new** (the kernel replayed our record) | new |
| `mid_data_write`, `mid_metadata_write` (need more than one mapping/buffer to trigger) | old, new | old, new, mixed |

plus a clean log after the unmount and `xfs_repair -n` staying silent. The
"new" timestamps are not guessed: `tests/tools/rw_replay_check.py` reads them
out of the complete log record in the image, which is what the kernel replays.

RW-2 doubles the matrix across an extend and a truncate
(`verify_crash_rw2_windows.ps1` + `rw2_crash_check.py`, replayed by
`verify_crash_rw2_linux.sh` + `rw2_crash_replay_check.py`): every point of both
write transactions, the data write, the flushes and the truncate transactions,
and the contract is old or new *size* with pixels that are never garbage.

RW-3 adds the namespace matrix:

```powershell
pwsh -File tests/scripts/verify_crash_rw3_windows.ps1 `
  -Exe build\src\RelWithDebInfo\xfswin.exe `
  -Tests build\tests\RelWithDebInfo\xfs_tests.exe -WorkDir out\crash-rw3
```

It kills `create` and `mkdir` (one transaction each), `unlink` (three: the
namespace record, the truncate, the ifree) and `rmdir` (two: the namespace
record and the ifree) at every crash point and hit. Each image is checked
before replay by `tests/tools/rw3_crash_check.py`: every written metadata buffer
individually intact, at most one torn newest record, the write-ahead contract
for every logged inode (a buffer carrying a complete record's LSN must match
that record's item), and - when the log is clean - the full inobt/AGI/directory
check plus an old-or-new namespace state. On Linux,
`tests/scripts/verify_crash_rw3_linux.sh` mounts every image (replay) and
requires via `rw3_crash_replay_check.py` that the name is absent or completely
created, or the original file/directory intact (with its original size and
content for unlink), then a clean log, silent `xfs_repair -n` and a passing
`rw3_probe.py`.

RW-4 adds the complex-namespace matrix:

```powershell
pwsh -File tests/scripts/verify_crash_rw4_windows.ps1 `
  -Exe build\src\RelWithDebInfo\xfswin.exe `
  -Tests build\tests\RelWithDebInfo\xfs_tests.exe -WorkDir out\crash-rw4
```

Eight scenarios, each killed at every crash point and every transaction hit:

| scenario | transactions | legal old | legal new |
|---|---|---|---|
| same-directory file rename | 1 | `/a` present, `/b` absent | `/a` absent, `/b` present (same inode/size) |
| cross-directory file rename | 1 | `A/f` | `B/f` |
| replace regular file | 3 (rename, truncate, ifree) | `src` + `dst` intact | `src` gone, `dst` serves the moved inode, old target freed |
| cross-parent directory move | 1 | `A/child`, A nlink 3 | `B/child`, B nlink 3, A nlink 2, ".." = B |
| replace empty directory | 2 (rename, ifree) | `s` + `t`, root nlink 4 | `t` only, root nlink 3 |
| hard link | 1 | one name, nlink 1 | both names, same inode, nlink 2 |
| inline symlink | 1 | `/sl` absent | `/sl` symlink, target byte-exact |
| remote symlink | 1 | `/slr` absent | `/slr` symlink, target byte-exact, blocks allocated |

`rw4_crash_check.py` checks each image before replay (intact buffers, at most
one torn record, write-ahead logging, and - when the log is clean - the full
`rw4_probe` namespace walk plus the scenario state). On Linux,
`verify_crash_rw4_linux.sh` mounts every image so the kernel replays the
journal, requires `rw4_crash_replay_check.py` to see exactly one of the two
legal namespaces (including parent link counts, hard-link identity and
`readlink` bytes), then unmounts and requires a clean log, a passing
`rw4_probe.py` (which also proves the replayed AGI unlinked lists are empty:
`xlog_recover_process_iunlinks` freed every orphan) and a silent
`xfs_repair -n`.

## Linux oracles (required for release)

These steps need a Linux environment. On the current development machine no
WSL/Docker installation is available, so they are scripted but not yet
executed here. Run them in CI or in a Linux VM/WSL distribution with
`xfsprogs` installed.

### A. Windows formatter → Linux validation

On Windows:

```powershell
.\build\src\RelWithDebInfo\xfswin.exe mkimage C:\temp\windows.img 300M
.\build\src\RelWithDebInfo\xfswin.exe format C:\temp\windows.img --yes-i-really-mean-it
copy C:\temp\windows.img \\wsl$\<distro>\tmp\windows.img   # or any transfer
```

On Linux:

```bash
sudo tests/scripts/verify_windows_image_linux.sh /tmp/windows.img
```

The script runs:

```bash
xfs_db -r -c 'sb 0' -c 'p' "$img"
xfs_repair -n "$img"          # must report no corruption
mount -o loop,ro "$img" /mnt  # must succeed
ls -laR /mnt
umount /mnt
```

Then (still on Linux, on a writable copy) exercise normal use:

```bash
truncate -s 300M copy.img && dd if=/tmp/windows.img of=copy.img conv=notrunc
sudo mkfs.xfs -f copy.img    # optional sanity of the toolchain
sudo mount -o loop copy.img /mnt
sudo touch /mnt/a /mnt/中文文件名.txt
sudo mkdir -p /mnt/dir/sub && sudo dd if=/dev/urandom of=/mnt/dir/big.bin bs=1M count=32
sudo ln -s /a /mnt/link
sudo umount /mnt
```

Copy the resulting image back to Windows and verify `xfswin check` and
`xfswin cat` (this is the reader test against a kernel-written filesystem).

### B. Golden images from Linux

```bash
sudo tests/scripts/make_golden_images.sh tests/images
```

The script creates (when run as root, loop-mounted and populated):

- empty default mkfs image
- empty image with all optional features off
- empty image with `bigtime=1` and with `nrext64=1`
- populated image: `hello.txt`, `folder/test.bin`, `中文文件名.txt`,
  `large.bin` (64 MiB), `sparse.img` (1 GiB sparse with a tail), symlink,
  hardlink, a 2000-file directory, deep directories, and a fragmented file
  requiring an extent B+tree.

Commit only small images (or none) to the repository; generate large ones in
CI. Expected content/baselines should be recorded from `xfs_db` output, not
by eyeballing Explorer.

### C. Differential testing with xfs_db

For every populated image, compare our answers with `xfs_db`:

```bash
# root inode
xfs_db -r -c 'inode 64' -c 'p core.mode core.size core.nlink core.format' img
# directory
xfs_db -r -c 'inode 64' -c 'p u' img
# extents of an inode
xfs_db -r -c 'inode <ino>' -c 'bmap' img
```

Our `xfswin stat` / `xfswin ls` output must match: inode number, size, mode,
extent list, block counts, timestamps.

## Corruption / fuzzing

The parser is designed to fail safely. `tests/integration/corruption_tests.cpp`
flips metadata bytes and requires an error or a clean parse, never a crash,
hang or out-of-range read. The libFuzzer harnesses in `tests/fuzz/` extend that
to the untrusted-input paths:

| Harness | Parser boundary |
|---|---|
| `fuzz_superblock` | superblock identity, feature masks, geometry, mount policy |
| `fuzz_ag` | AGF / AGI / AGFL headers and AGFL entries |
| `fuzz_inode` | v3 inode, data/attr forks, bmbt root, symlink targets |
| `fuzz_btree` | btree block verification and bounded tree walking (cycles, levels) |
| `fuzz_directory` | shortform directory entries, hashes and lookup |
| `fuzz_xattr` | shortform attribute fork and name/value accounting |
| `fuzz_log_item` | log scan, transaction reconstruction, item decode and replay |

Each harness has a raw pass (every check must reject arbitrary bytes safely)
and a normalized pass that repairs only identity fields and checksums, so the
value parsers are reached instead of stopping at the first magic/CRC check.
They link `xfs_core` only: no WinFsp, CLI or Windows dependency.

Build and run locally (Linux, Clang):

```bash
cmake -S . -B build-fuzz -G Ninja -DCMAKE_CXX_COMPILER=clang++ \
  -DXFSWIN_BUILD_TESTS=OFF -DXFSWIN_BUILD_WINFSP=OFF \
  -DXFSWIN_BUILD_FUZZERS=ON -DXFSWIN_WARNINGS_AS_ERRORS=ON
cmake --build build-fuzz -j "$(nproc)"

# Structurally valid seeds from a real image.
truncate -s 512M seed.img
mkfs.xfs -f -b size=4096 -s size=512 -i size=512 seed.img
python3 tests/fuzz/make_corpus.py seed.img build-fuzz/corpus

./build-fuzz/tests/fuzz/fuzz_inode build-fuzz/corpus/fuzz_inode \
  -runs=100000 -max_len=8192 -timeout=15
```

CI runs every harness for a bounded 20,000 inputs with the seed corpus. A
crash, sanitizer report or hang fails the job and uploads the reproducer. The
harnesses are not a substitute for the Linux kernel / `xfs_repair` oracles:
they prove rejection safety, not on-disk correctness.

## FUZZ-2: stateful operation and crash fuzzing

The parser harnesses above are byte-level and stateless.  FUZZ-2 adds a
model-based, stateful layer: a deterministic generator emits legal mutations,
an independent abstract filesystem predicts the result, the real writer
mutates a formatted image, and Linux/xfsprogs judge the bytes.  Crash runs use
the existing `XFSWIN_CRASH_AT` points and recover either through the project
engine or through the kernel's own journal replay.

See [STATEFUL_FUZZING.md](STATEFUL_FUZZING.md) for the architecture,
operation list, model, crash contract, ENOSPC policy, failure minimization and
the four real bugs found by the first campaign.

Local smoke:

```bash
cmake -S . -B build -G Ninja -DCMAKE_CXX_COMPILER=clang++ \
  -DXFSWIN_BUILD_TESTS=ON -DXFSWIN_BUILD_WINFSP=OFF \
  -DXFSWIN_WARNINGS_AS_ERRORS=ON
cmake --build build -j "$(nproc)"
ctest --test-dir build --output-on-failure

# A longer deterministic mixed sequence with a manifest:
./build/tests/stateful_fuzz --seed 0x73a8175d0c41a9e3 --steps 500 \
  --image out/stateful.img --trace out/stateful.trace.txt \
  --manifest out/stateful.manifest.json \
  --profile modern --workload mixed

# Linux qualification (root; xfsprogs/kernel):
sudo tests/scripts/verify_stateful_linux.sh out/stateful.img \
  out/stateful.manifest.json

# Crash matrix (project recovery + kernel replay):
sudo EXE=build/tests/stateful_fuzz tests/scripts/fuzz2_crash_matrix.sh
```

A failing run prints the seed, operation, crash point and an exact command;
`--ops-out`/`--ops-file` and `tests/scripts/reduce_stateful_trace.py` turn it
into a small textual operation reproducer.

CI adds `linux-stateful-fuzz`, `linux-stateful-fuzz-sanitizer`,
Windows-generated stateful images and `linux-verify-stateful-windows`, while
all existing RW-0..RW-6E crash, recovery and Linux-oracle jobs remain hard
gates.

## CONC-1: deterministic concurrency

The concurrency suite locks the project mutexes through test hooks and drives
operations one deterministic turn at a time. No test relies on a thread
start order, a random sleep or a rerun. The full architecture, sync points,
invariant classes, coverage matrix, sanitizer scope and blind spots are in
`docs/CONCURRENCY.md`.

```bash
cmake -S . -B build-conc -G Ninja -DCMAKE_CXX_COMPILER=clang++ \
  -DXFSWIN_BUILD_TESTS=ON -DXFSWIN_BUILD_WINFSP=OFF \
  -DXFSWIN_CONCURRENCY_HOOKS=ON -DXFSWIN_WARNINGS_AS_ERRORS=ON
cmake --build build-conc -j "$(nproc)"
./build-conc/tests/xfs_tests --filter=conc_
```

The seeded stress tests export their final images after a clean unmount:
`XFSWIN_CONC_IMAGE_DIR=<dir> ./build-conc/tests/xfs_tests
--filter=conc_stress` writes `conc-mixed.img`, `conc-shared-names.img` and
`conc-cow.img`. `XFSWIN_CONC_IMAGE_OUT` still selects one explicit path.
`tests/scripts/verify_conc_image_linux.sh` runs the full external chain:
`xfs_repair -n`, the independent raw content/namespace probe, a real kernel
mount with the mounted semantic check, `xfs_scrub -n`, clean-log check and a
second `xfs_repair -n`. `tests/tools/conc_cow_probe.py` and
`tests/tools/conc_mount_probe.py` are independent of the C++ implementation.

CI: `linux-concurrency` (hooks build + full suite + Linux oracle chain),
`linux-concurrency-sanitizer` (ASan/UBSan), `linux-concurrency-tsan` (TSan),
`linux-concurrency-soak` (weekly/manual, 8 threads, three seeds),
`windows-concurrency-core` + `linux-verify-conc-windows` (MSVC core images
verified on Linux), and the `windows-mount` concurrent WinFsp step +
`linux-verify-conc-winfsp` (real driver threads, sha256 manifest re-read on
Linux). The mounted test also keeps a real WinFsp handle open across rename,
POSIX unlink and creation of a replacement at the same name. A separate DELETE
handle sets `FileDispositionInfoEx` with `DELETE | POSIX_SEMANTICS` and closes
before the test asserts that the name is gone; the original data handle remains
open, matching the [Windows disposition contract](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddk/ns-ntddk-_file_disposition_information_ex).
Event handshakes order writes and durable flushes through the orphan handle; the replacement's
bytes must remain unchanged. `open-handle-schedule.txt` retains the operation
order on success and failure. This Windows scenario requires an actual Actions
run; Linux compilation is not evidence that it passed.

The known coverage boundaries are listed in `docs/CONCURRENCY.md`; no bounded
scenario qualifies arbitrary schedules, physical power loss or new hardware.

## Regression rule

Any bug found in the wild must first become a failing test (unit, synthetic
image, or golden image), then be fixed. Do not "fix" metadata by guessing.
## CI (GitHub Actions, `.github/workflows/ci.yml`)

Every push runs the portable build gates first:

* **linux-build-test** (ubuntu-24.04, GCC and Clang matrix): configures the
  portable core and tests with `XFSWIN_WARNINGS_AS_ERRORS=ON`, builds, and runs
  the complete unit/integration suite. No WinFsp, Windows CLI or raw device is
  involved.
* **linux-sanitizer** (ubuntu-24.04, Clang): the same suite with ASan and UBSan.
  Leak detection is disabled because the tests intentionally keep process-wide
  fixtures alive; any use-after-free, out-of-bounds access or undefined
  behaviour still aborts the job.
* **linux-fuzz-smoke** (ubuntu-24.04): builds every `tests/fuzz/` harness with
  libFuzzer, generates seeds from a real `mkfs.xfs` image and runs each harness
  for a bounded number of inputs. Failures upload the reproducer.

Then the product-specific matrix runs:

1. **windows-build**, then **windows-build-test** (windows-2022): the build job
   compiles with MSVC, with the core library held to warnings-as-errors
   (`/W4 /WX`), and uploads `xfswin.exe`, `xfs_tests.exe` and
   `stateful_fuzz.exe`; the test job downloads those binaries and runs the full
   test suite (including the journal, allocator, namespace and RW-4 tests),
   formats a
   300 MiB image, runs `xfswin check`, cross-checks the image with the
   independent Python probe, builds the fixture image (one allocated file) and
   probes it, exercises the CLI write path (`pwrite`, growth, truncate,
   refusals, `check` after the writes), generates the RW-2 round-trip images
   (`verify_rw2_windows.ps1`), the RW-3 round-trip images
   (`verify_rw3_windows.ps1`: create, mkdir, unlink, rmdir, and directories in
   all four formats - shortform, block, leaf with churn and node - all
   verified with `rw3_probe.py`), the RW-4 round-trip images
   (`verify_rw4_windows.ps1`: rename, replace, directory moves, hard links,
   inline/remote symlinks, a node-format directory with a replace inside it,
   all verified with `rw4_probe.py` and its namespace model)
   and runs all four crash matrices (`verify_crash_windows.ps1`,
   `verify_crash_rw2_windows.ps1`, `verify_crash_rw3_windows.ps1`,
   `verify_crash_rw4_windows.ps1`), uploading every image for the Linux jobs.
2. **linux-reference-probe** (ubuntu-24.04): dumps what the distro's real
   `mkfs.xfs` produces (geometries, root/rt inodes, AGI/AGF counters, repair
   output) for comparison against the formatter.
3. **linux-verify-windows** (ubuntu-24.04): takes the Windows-formatted image
   and runs the real `xfs_db` + `xfs_repair -n` + loop mounts (read-only and a
   writable copy), verifies the fixture image with `xfs_repair -n`, `xfs_db`
   and a content check, then populates the Windows-formatted image for the
   read-write round trip (`make_rw_image.sh`) and uploads it with the overlay
   and recipe. It also creates a *populated golden image* using Linux
   `mkfs.xfs` and the kernel (Unicode names, large file, sparse file, extent
   btree, 5000-entry directory, symlink, hardlink) plus a sha256 manifest.
4. **windows-read-linux-image**: runs `xfswin check` and compares directory
   listings, sizes, sha256 hashes, sparse/large file contents and symlink
   targets against the Linux-generated manifest (differential test).
5. **windows-mount**: installs the WinFsp runtime, builds with the WinFsp SDK,
   runs `xfswin selftest` (adapter callbacks without the driver, read-only and
   read-write, including RW-3 create/mkdir/delete-on-close/rmdir and RW-4
   rename/replace-with-open-handle/hard-link/symlink), mounts the
   Linux image at `X:`, verifies reads/hashes/Unicode names, asserts that every
   write-path callback is rejected as write-protected, then mounts the
   read-write image with `--rw`, overwrites bytes through the
   WinFsp `Write` callback, exercises growth, append handles and `SetEndOfFile`
   on an existing file, exercises create/mkdir/delete/rmdir/rename (with
   symlink creation and writes to 0444 files still refused), writes a second
   overlay through `xfswin pwrite` and uploads the modified image.
6. **linux-verify-rw** (ubuntu-24.04): verifies the read-write round trip:
   `xfs_repair -n` must stay clean, the two modified files must match the
   content regenerated by `tests/tools/rw_content.py` with the overlays
   applied, and every other file must be byte-identical to the pristine image.
   It also runs `tests/tools/log_probe.py` over the Linux-written and
   Windows-modified logs, so the parser oracle stays compatible with records
   the kernel writes.
7. **linux-verify-crash** (ubuntu-24.04): mounts every crash image from job 1,
   which makes the kernel *replay* the log record this project wrote, and
   requires the window contract from `docs/TESTING.md` §5 (old timestamps
   before the record is durable, the logged new ones after it, data old or new,
   a clean log afterwards and `xfs_repair -n` silence).
8. **linux-verify-rw2** (ubuntu-24.04): mounts the Windows-extended,
   Windows-truncated, block-reusing and btree-format images (allocator and
   extent-map mutations), verifies their content through the kernel and with
   the independent `rw2_probe.py`, requires `xfs_repair -n` silence, then
   appends to the extended file so the reverse job can read it back.
9. **linux-verify-rw2-crash** (ubuntu-24.04): replays every crash window of an
   extend and a truncate (`verify_crash_rw2_linux.sh`) and requires a legal old
   or new state with a clean log and clean repair.
10. **windows-verify-rw2-reverse** (windows-2022): reads the image Linux
    appended to with `xfswin cat` and checks the size and tail bytes - the
    reverse direction of interoperability (Linux continues writing, Windows
    reads it back).
11. **linux-verify-rw3** (ubuntu-24.04): mounts the RW-3 images (shortform
    files and directories, all four directory formats including a grown leaf
    directory with churn and a node-format directory), verifies the exact
    names/types/sizes/contents through the
    kernel from the manifest, requires `xfs_repair -n` silence and a clean log,
    then creates, writes and removes files and directories inside the
    Windows-created `/r3dir` so the reverse job can read the result back.
12. **linux-verify-rw3-crash** (ubuntu-24.04): replays every RW-3 crash window
    (create, mkdir, unlink, rmdir) and requires the old or the complete new
    state, a clean log after replay, `xfs_repair -n` silence and a passing
    structural oracle.
13. **windows-verify-rw3-reverse** (windows-2022): lists the Linux-modified
    image with `xfswin ls`, checks that the Linux-created names are visible and
    the deleted one is gone, and reads the Linux-written content back with
    `xfswin cat`.
14. **linux-verify-rw4** (ubuntu-24.04): mounts the RW-4 images (same-directory
    and cross-directory renames, file and empty-directory replacement, a
    node-format directory with a replace inside it, inline/remote/dangling/
    Unicode symlinks), verifies every name, size, content, symlink target and
    hard-link inode/nlink through the kernel from the manifest, requires
    `xfs_repair -n` silence and a clean log, then renames files and
    directories, hard-links and symlinks inside the Windows-created tree for
    the reverse job.
15. **linux-verify-rw4-crash** (ubuntu-24.04): replays every RW-4 crash window
    (rename, replace, directory move, link, symlink) and requires one of the
    two legal namespaces, a clean log after replay, `xfs_repair -n` silence and
    a passing structural oracle.
16. **windows-verify-rw4-reverse** (windows-2022): reads the Linux-modified
    image (including `readlink`-exact symlink targets and the shared hard-link
    inode) with `xfswin stat`/`ls`, then renames, links and unlinks on the
    Linux-created tree and re-probes the result.
17. **windows-rawdevice-vhd** (windows-2022, Administrator): creates a fixed
    VHD, attaches it as a real disk, formats it through `\\.\PhysicalDriveN`
    with the raw device backend, reads it back with `info`/`check`/`ls`, and
    detaches it. Uploads the VHD.
18. **linux-verify-rawdevice** (ubuntu-24.04): strips the 512-byte VHD footer
    from the artifact and runs the full Linux verification (`xfs_db`,
    `xfs_repair -n`, read-only mount, writable copy) on the filesystem written
    through the raw device path -- the CI stand-in for Case C hardware.

This is the environment-independent version of the Linux/WinFsp acceptance
checks; see the jobs for the exact commands.

### DEV-1 device qualification jobs

DEV-1 adds three jobs next to the existing raw-device pair:

* **windows-vhd-device** (windows-2022, Administrator): creates a fixed VHD,
  attaches it, runs `device-info`/`device-check`, the destructive
  `device-selftest`, the fault matrix (`write_fail`, `flush_fail`,
  `invalidate_after` must fail; `write_short`, `read_short` must be completed),
  formats through `\\.\PhysicalDriveN`, checks it and detaches it.
* **windows-vhd-winfsp** (windows-2022, Administrator): installs WinFsp, builds
  with the SDK, repeats the VHD qualification through the real WinFsp
  read-write mount (create/write/rename/delete), requires a successful clean
  unmount and then detaches the VHD while a second mount is open.  Windows may
  refuse the detach or allow it; either way the mount must not hang, must not
  reconnect to a reused disk number and must not report a successful clean
  unmount after the device disappeared.
* **linux-verify-windows-vhd** (ubuntu-24.04): runs
  `tests/scripts/verify_device_linux.sh` on the WinFsp VHD: the probe's
  AG-packed log-decode selftest (a non-power-of-two AG vector that the VHD
  geometry cannot distinguish), `xfs_repair -n`, the independent Python
  raw-image probe, a kernel mount with semantic checks, `xfs_scrub -n`, a clean
  unmount, `xfs_logprint` and a second `xfs_repair -n`.

The portable policy/geometry/lifecycle and >2 TiB image tests
(`tests/unit/device_tests.cpp`) run in `windows-build-test` and in every Linux
unit job.  Removable media and real fixed disks are manual qualifications; see
`docs/WINDOWS_BLOCK_DEVICE.md`.

### UX-1 device discovery, interactive mount and automount jobs

UX-1 adds a fixture generator and five Windows verification scripts.  The
fixtures are real filesystems created on Linux, so discovery and mounting are
exercised against bytes the Windows formatter did not produce.

`tests/scripts/make_ux_images_linux.sh` (root; needs `mkfs.xfs`, `mkfs.ext4`,
`sgdisk`, `qemu-img`, `losetup`, `xfs_repair`, `xfs_db` and `python3`) creates:

* a 384 MiB minimal-profile XFS partition labelled `UX1-SINGLE`;
* a GPT disk with two XFS partitions (`UX1-PART-A`, `UX1-PART-B`) and an ext4
  partition between them;
* a whole-disk XFS image (no partition table);
* a 352 MiB GPT disk whose only partition is ext4 (`UX1-NOT-XFS`);
* two XFS filesystems with the same label `UX1-SAME` and different UUIDs;
* corrupt-superblock and unsupported-feature derivatives of `UX1-SINGLE`;
* a genuinely dirty journal, captured by
  `make_dirty_logs_linux.sh` (`SCENARIOS=create`) from a real interrupted
  write.

Each XFS fixture contains `hello.txt`, a deterministic 256 KiB `payload.bin`
and its `payload.sha256`.  The generator wraps the raw disks as fixed VHD and
VHDX, runs `qemu-img check`, `xfs_repair -n` on the pristine payloads and the
dirty-journal probe, and writes `ux-fixtures.json` (format, expectations,
partition offsets/lengths, UUIDs, labels, filesystem/free bytes, journal
state, SHA-256).  `tests/tools/ux_fixture_tools.py` provides the VHD footer,
corrupt-superblock and unsupported-feature transformations.

`tests/scripts/ux_common.ps1` holds the shared helpers: fixture transfer
verification (every file hashed against the manifest), read-only VHD/VHDX
attachment through `diskpart`, shared-read process capture, mount start/stop,
and `Assert-UxNoWrites`, which re-hashes the fixture files after a scenario.
Because the disks are attached read-only and the images are hashed before and
after, any write performed by discovery or a read-only mount fails the test.

The Windows UX verification jobs use elevation, the installed WinFsp runtime
and a WinFsp-enabled `xfswin.exe`. The x64 test artifact also stages
`winfsp-x64.dll` beside the executable. This layout is specific to CI.
The release manifest rejects app-local WinFsp DLLs in the portable package.
The Linux oracle runs on the resulting disk artifact.

* `verify_ux_discovery_windows.ps1` — `xfswin devices` over `no-xfs`,
  `single-vhdx`, `whole-disk-vhd`, `multi-partition` (exactly two XFS entries,
  the ext4 partition ignored), `multiple-disks`, `same-label-different-uuid`,
  `corrupt-superblock` (reported as damaged, not mountable),
  `unsupported-feature` (reported with the unsupported feature) and
  `dirty-journal` (valid entry plus `[journal dirty]`).
* `verify_ux_interactive_windows.ps1` — real console prompts driven through
  redirected stdin: number, UUID and label selection; automatic and explicit
  drive letters; a preferred letter occupied by `subst` (fallback message,
  SUBST untouched); a failed mount leaving no drive letter; and the legacy
  `xfswin mount <raw device> <letter>` form.
* `verify_ux_explorer_windows.ps1` — `GetVolumeInformationW`,
  `GetDiskFreeSpaceExW`, `.NET DriveInfo` and `Win32_LogicalDisk` against a
  mounted VHD: file system `XFS`, XFS label, UUID-derived serial,
  `FILE_READ_ONLY_VOLUME`, capacity equal to `dblocks * block_size` and free
  space equal to `fdblocks * block_size` from the superblock (not the VHD
  size), plus a refused write.
* `verify_ux_automount_windows.ps1` — installs the real SCM service and
  replaces the machine-wide `%ProgramData%\xfswin\automount.ini` (backed up
  and restored): install/uninstall/status, start with the device already
  inserted, default read-only, service restart, removal and immediate
  reinsertion (fresh mount, one session only), preferred letter `C:`
  fallback, two same-label/different-UUID devices with independent mounts and
  serial numbers, and rejection of the legacy `--rw-experimental` enrollment
  without `--device-write-qualification` (exit code 3). Canonical `--rw`
  enrollment is covered by the takeover test below. This script is CI-only.
* `verify_ux_takeover_windows.ps1` — the drive-letter takeover and persistent
  read-write pass on the `single-basic` fixture (the XFS payload on a
  Microsoft basic-data partition, the only partition type Windows gives a RAW
  volume and a drive letter): same-letter takeover, preferred/RAW release
  ordering, an occupied preferred letter, an injected WinFsp failure after
  `DeleteVolumeMountPointW` (a persistent sentinel keeps every WinFsp start
  failing until the test clears it, so rollback restores the RAW mount point
  and no later device event can mask it), service
  stop/restart, physical removal without restoring a dead volume, reinsertion
  at the remembered letter with no late RAW mount point, an RW session that
  survives discovery passes unable to open its exclusively-held disk,
  `automount enable --rw` enrollment, Win32 file operations, the
  identity-mismatch read-only fallback, and a final RW pass whose VHDX is
  handed to the Linux oracle.  CI-only; it replaces the machine-wide
  automount configuration (backed up and restored).
* `verify_ux_rw_image_linux.sh` — the independent Linux XFS oracle for that
  VHDX: `qemu-img check`, conversion, GPT partition mapping, `xfs_repair -n`,
  a read-only kernel mount with semantic file checks, and `xfs_scrub -n` when
  the runner kernel provides the online scrub ioctl (otherwise recorded as a
  skip).
* `windows-automount-events` runs the injected event sequences through
  `xfs_tests --filter=ux_automount`: debounce/coalescing, bounded retry for a
  not-ready device, no retry for filesystem/policy refusals, removal,
  reinsertion, identity-pin mismatch and one failure not disturbing another
  session.  No USB hardware is involved.

The CI jobs are named exactly:

* **linux-verify-ux-images** (ubuntu-24.04, root) — builds and independently
  verifies the fixtures and uploads the `ux-images` artifact;
* **windows-ux-build** (windows-2022) — the shared WinFsp build
  (`xfswin-winfsp`);
* **windows-device-discovery** (windows-2022, Administrator);
* **windows-interactive-mount** (windows-2022, Administrator) — runs
  `--filter=ux_selection`, `--filter=ux_drive_letter` and the interactive
  script;
* **windows-automount-events** (windows-2022) — `--filter=ux_automount` and
  the whole `ux_` matrix;
* **windows-automount-vhd** (windows-2022, Administrator);
* **windows-automount-takeover** (windows-2022, Administrator) — the RAW
  drive-letter takeover, rollback, service stop/restart, removal/reinsertion
  and persistent read-write enrollment of `verify_ux_takeover_windows.ps1`;
* **linux-verify-ux-rw-image** (ubuntu-24.04, root) — the Linux XFS oracle on
  the VHDX the Windows read-write mount produced;
* **windows-explorer-volume-info** (windows-2022, Administrator).

The selection/drive-answer logic, the drive-letter allocator, the discovery
record formatting, the automount configuration model and the event state
machine are portable and also run in every Linux unit job.  Real USB
insertion/removal and the DEV-1R removable write profile remain manual
evidence; see `docs/UX.md` and
`docs/DEV1_REMOVABLE_QUALIFICATION.md`.

## RW-5: journal recovery

The recovery milestone adds three independent verification layers on top of the
writer crash matrices:

19. **windows-recover-windows-crash** (windows-2022, matrix rw/rw2/rw3/rw4):
    takes the crash images the existing matrix jobs already produce, runs
    `xfswin recover --yes-i-really-mean-it` on a copy of each, and requires from
    Windows: the structural differential (`xfswin journal --json` vs
    `tests/tools/recovery_probe.py`) before and after recovery, a clean journal
    afterwards and `xfswin check` to pass. Uploads the recovered copies.
20. **linux-verify-windows-recovery** (ubuntu-24.04, same matrix): for every
    image Windows recovered: the independent probe must see a clean log,
    `xfs_repair -n` must be silent, the filesystem must mount (so Linux must
    *not* have to replay anything) and the root directory must be readable.
    The clean log after the read-only mount is re-checked.
21. **linux-generate-dirty-logs** (ubuntu-24.04, root): builds the operation
    matrix (timestamp, extend, truncate, create, unlink, mkdir, rmdir, rename
    same/cross/replace, hardlink, symlink inline/remote) on freshly formatted
    minimal-profile filesystems, and captures each one by copying the loop
    backing file right after the operation's fsync, inside the same process: the
    copy sees every completed write whole, and a torn newest record is exactly
    what recovery trims. The filesystem is deliberately *not* frozen - a freeze
    (which a device-mapper suspend of a mounted device performs) quiesces the
    log, writes the metadata back and moves the tail past the operation, so the
    window would contain nothing but covering records. A stream of unforced
    noise writes (outside the manifest tree) keeps the CIL busy until the copy
    for the same reason. A captured phase whose transactions contain no
    operation item is retried (up to three attempts). The expected
    post-operation namespace/content (including `mtime_ns`) is recorded in a
    manifest before the capture, `xfs_logprint -t` output is kept for the
    differential, and the generator itself replays a copy of every snapshot with
    the Linux kernel and requires it to reach the manifest state: a fixture is
    only uploaded if Linux itself can replay it. The generator fails if a
    snapshot is not dirty or carries no operation.
22. **windows-recover-linux-logs** (windows-2022): replays those real
    Linux-written dirty logs with `xfswin recover`, with the same differential
    and clean-journal/check requirements as (19), and keeps the manifests next
    to the recovered images.
23. **linux-verify-cross-recovery** (ubuntu-24.04): mounts the Windows-replayed
    Linux logs, compares namespace/content against the manifests recorded
    before the crash, requires `xfs_repair -n` silence and a clean log. This is
    the most important acceptance chain of RW-5: Linux kernel -> dirty log ->
    Windows replay -> Linux accepts.
24. **windows-recovery-crash-matrix** (windows-2022, matrix rw2/rw3/rw4):
    kills `xfswin` inside recovery at every `recovery_*` crash point
    (`recovery_scan`, `recovery_before_pass2`, `recovery_after_transaction`,
    `recovery_mid_buffer`, `recovery_after_metadata_flush`,
    `recovery_before_intents`, `recovery_mid_intents`,
    `recovery_before_iunlinks`, `recovery_mid_iunlinks`,
    `recovery_before_log_clean`, `recovery_after_log_clean`), restarts recovery
    on the same copy and requires convergence: a clean journal and a passing
    `check`. Points that need a phase the image does not contain (e.g.
    `recovery_mid_intents` without intents) are allowed to complete normally.
25. **linux-verify-recovery-crash** (ubuntu-24.04): runs the same Linux
    verification as (20) on the crash-restarted images.

Local equivalents (the unit tests cover the same contracts without processes):

```powershell
# recover a crash image and check it end to end
pwsh tests/scripts/verify_recovery_windows.ps1 -Exe build\src\RelWithDebInfo\xfswin.exe `
    -WorkDir crash-rw4 -OutDir recovered -MaxImages 4

# crash recovery at every recovery phase, restart, converge
pwsh tests/scripts/verify_recovery_crash_windows.ps1 -Exe build\src\RelWithDebInfo\xfswin.exe `
    -WorkDir crash-rw4 -OutDir recovery-crash -Images 1
```

On Linux (root):

```bash
sudo bash tests/scripts/make_dirty_logs_linux.sh dirty-logs
sudo bash tests/scripts/verify_recovery_linux.sh recovered-linux
```

The unit tests in `tests/unit/recovery_tests.cpp` pin the scanner (clean /
dirty / wrap / cycle bump / torn tail / uncommitted / unsupported / split
continuation / multi-item transactions), the replay (buffer LSN+CRC stamping,
newer-metadata skip, cancellation, refusal before any write), the completion
phases (EFI free + EFD + no double free after a second recovery, AGI unlinked
freeing) and recovery restartability at every write (`FailAfterWrites`).

## QUAL-2: Linux-derived buffer cancellation evidence

Buffer cancellation (`XFS_BLF_CANCEL`) is qualified on real Linux output in
both directions. The five jobs are:

26. **linux-generate-buffer-cancel** (ubuntu-24.04, root): mounts a 512 MiB
    rmapbt filesystem through a device-mapper snapshot origin, runs
    `tests/tools/buffer_cancel_workload.py` (fragmented bmbt files, node-format
    directory churn, inode-batch create/unlink), and takes atomic
    `dm-snapshot` copies of the mounted origin while the deferred-free intents
    pin the log tail. Every snapshot is probed with the independent raw-log
    reader `tests/tools/cancel_probe.py`; a snapshot is kept only when its log
    carries a cancel and the probe reports no encoding anomalies. Each fixture
    is confirmed independently by `cancel_probe.py` and `xfs_logprint`
    (`BUF: #regs:1 ... flags:0x2`) and by mounting a copy in the Linux kernel
    (the kernel must replay it) with a silent `xfs_repair -n`; the manifest
    records kernel, xfsprogs, mkfs options, superblock geometry and SHA-256.
    The hosted runner kernel has no online scrub ioctl; `xfs_scrub -n` records
    that specific skip instead of a pass. Any other scrub/repair complaint
    fails the job.
27. **windows-recover-linux-buffer-cancel** (windows-2022): for every fixture,
    compares `xfswin journal --json` against `recovery_probe.py` and the
    fixture's `xfs_logprint` output, requires `cancel_probe.py` to find at
    least one cancel, then runs `xfswin recover --yes-i-really-mean-it` and
    requires a clean journal, a passing `xfswin check` and a second oracle
    match. Uploads the recovered images.
28. **linux-verify-windows-buffer-cancel-recovery** (ubuntu-24.04, root):
    requires the recovered image to have a clean log before mounting (the
    kernel must not replay anything), mounts it read-write, runs `xfs_scrub -n`
    when the kernel provides the ioctl, writes and reads back a canary file,
    requires a clean unmount, and requires `xfs_repair -n` to be silent both
    before and after the mount.
29. **windows-generate-buffer-cancel** (windows-2022): `stateful_fuzz` writes a
    dirty image that cancels the bmbt block of `/big` at a crash point; the
    independent probe and `compare_logprint.py` confirm the encoding before
    the image is uploaded.
30. **linux-recover-windows-buffer-cancel** (ubuntu-24.04, root with reference
    xfsprogs 7.2.0): replays the Windows image with the real kernel, requires
    the cancel flag in `xfs_logprint`, a clean log after the kernel replay,
    a silent `xfs_repair -n` and a clean unmount (scrub when available).

The qualifying run at commit `2d3e69c` (capture kernel 7.0.0-1017-azure,
xfsprogs 6.6.0; reference xfsprogs 7.2.0 for the Windows-image replay)
captured three fixtures in five snapshots: `cancel-bmbt.img` (329 cancels),
`cancel-dir.img` (279) and `cancel-inode.img` (4,270). `cancel_probe.py`
reported zero anomalies for all of them, every item used the Linux stale
encoding (`blf_size = 1`, one `20 + 4 * blf_map_size` region, zero map,
`blf_map_size = ceil(len / 8)`), and the `xfs_logprint` cancel counts matched
exactly. Windows recovered all three with every cancel reference consumed and
a clean log; new owners after cancellation were replayed (`cancel-dir`: 10
buffers, 672 inodes, 11 ICREATE clusters; `cancel-inode`: 48 buffers, 584
inodes, 10 ICREATE clusters; `cancel-bmbt`: no post-cancel owner in that
window), and Linux mounted the recovered images without a replay, with silent
repair before and after. In the reverse direction Windows wrote a cancel item
with the same Linux encoding and the Linux kernel replayed it, ending with a
clean log, a passing canary and silent repair. `xfs_scrub -n` could not run on
the hosted kernel because it has no online scrub ioctl; that skip is recorded
in every scrub log and is not treated as a pass.

Local equivalents (root; the Windows recovery script runs on Windows):

```bash
sudo bash tests/scripts/make_buffer_cancel_linux.sh buffer-cancel
pwsh tests/scripts/verify_recovery_windows.ps1 -Exe build\src\RelWithDebInfo\xfswin.exe `
    -WorkDir buffer-cancel -OutDir recovered-linux-cancel -RequireCancel
sudo bash tests/scripts/verify_buffer_cancel_recovery_linux.sh recovered-linux-cancel
sudo bash tests/scripts/verify_windows_buffer_cancel_linux.sh windows-cancel
```

The unit tests in `tests/unit/recovery_tests.cpp` pin the cancel table
(refcounts across transactions), the stale encodings Linux cannot produce
(payload region, buffer-type/inode bits, non-zero map, undefined flags,
out-of-device range), reverse-log cancel order, the cancel -> reuse -> cancel
-> reuse chain, and the writer's cancel/revive contract.

## RW-6A: modern inode features

### Unit tests (`tests/unit/rw6_tests.cpp`)

- formatter modern profile: feature bits, `sb_spino_align`, new inode
  `BIGTIME|NREXT64`, NREXT64 padding, `check` clean;
- finobt/inobtcount split: a 1 KiB-block filesystem grows 64 chunks, forces
  both trees to level 2, then fills every chunk (finobt collapse to a leaf
  root) and frees them again (records removed, `agi_iblocks/fblocks == 1`);
- bigtime: pre-1970, 2100 and ~2223 timestamps survive
  `SetFileTimes`/`GetFileInfo` exactly; a legacy filesystem refuses a 2100
  timestamp instead of truncating it;
- NREXT64: 30 separated extents force btree format; `di_big_nextents`,
  `di_big_anextents == 0`, `di_nrext64_pad == 0` and the independent count
  reader agree;
- sparse chunks: AG0 free space is fragmented, a full 32-block chunk cannot
  fit, a 16-block aligned range is freed, `PreallocateChunk` creates a
  `count=32` sparse record, allocating/freeing all backed inodes removes the
  record and frees exactly the 16 backing blocks.

Related regression tests in `journal_tests.cpp` and `unit_tests.cpp` cover
log positions beyond `sb_logblocks` (LSNs count 512-byte basic blocks, not
filesystem blocks) and encoded extent addresses in non-power-of-two AGs.
The latter accepts valid last-AG extents even when their encoded addresses
exceed `sb_dblocks`, but still rejects AG padding and cross-AG ranges.

### Independent oracle (`tests/tools/rw6_inode_probe.py`)

A standalone Python implementation parses the superblock, AGI, every inobt and
finobt level, the bnobt free space, sparse backing runs and every backed inode
image. It checks the identities:

```text
sum(AGI count/free) == sb_icount/sb_ifree
sum(AGF freeblks + flcount + btreeblks) == sb_fdblocks
agi_iblocks/agi_fblocks == reachable inobt/finobt blocks
finobt record == inobt record for every free chunk
freecount == popcount(ir_free & allocmask)
backed inode blocks not in the free-space tree
```

`xfs_repair -n` remains the hard gate; the oracle cannot replace it.

### CI jobs

```text
linux-generate-rw6-modern        distro mkfs.xfs + populated modern image
linux-verify-rw6-formatted       Windows formatter image through xfs_repair/mount
linux-verify-rw6-sparse          Windows sparse-chunk fixture (nonzero holemask)
windows-rw6-modern-roundtrip     Windows mutations + rw6 oracle
linux-verify-rw6-modern          xfs_repair/mount + Linux reverse mutation
windows-verify-rw6-reverse       Windows rereads Linux-mutated image
windows-rw6-crash                every crash point on the modern profile
linux-verify-rw6-crash           recovered crash images through the kernel
linux-generate-rw6-dirty         Linux dirty logs with modern features
windows-recover-rw6-dirty        RW-5 replay + rw6 oracle
linux-verify-rw6-cross-recovery  Linux mounts/replays the result
```

Linux crash verification expands and verifies one archive at a time, then
removes that image before expanding the next. All 176 cases remain mandatory;
the runner need not hold roughly 69 GiB of uncompressed images simultaneously.

`xfs_tests --make-rw6-sparse out/sparse.img` creates a 1 KiB-block modern
filesystem with a formatter chunk plus a real sparse chunk: the allocator has
backed 16 of the 64 logical slots, so the record has a nonzero `ir_holemask`.
CI runs the independent oracle on it, then the Linux kernel and `xfs_repair`
on a read-only mount and a writable copy.

The Linux images are created with the distribution's `mkfs.xfs` using
`finobt=1,inobtcount=1,bigtime=1,sparse=1,nrext64=1` and explicitly
`rmapbt=0,reflink=0` (parent pointers are disabled when the local mkfs
supports `-n parent=`). The default profile keeps the old minimal tests
unchanged; `xfswin format --modern-inode-profile` creates the same feature set
locally, which is also what the Windows-only tests and crash matrix use.

## RW-6D: native extended attributes

`tests/unit/rw6d_tests.cpp` runs against real images for every profile
combination (`reflink/rmapbt` off/on) and ends every scenario with a clean
unmount plus `CheckConsistency`, which verifies attribute extents, DA blocks,
remote values, `di_nblocks` and attribute rmap ownership:

- shortform, leaf, remote, namespace and `XATTR_CREATE`/`XATTR_REPLACE`
  semantics;
- growth to a level-2 DA node, remote replacement, and shrink back through
  leaf to no fork;
- data-fork extents → btree conversion when the attribute fork appears, and
  the retained empty shortform fork on a data-btree inode;
- attribute BMBT creation, inode deletion with data/tree/remote blocks;
- hash collisions and duplicate-key replacement ordering;
- reverse node → leaf → shortform → none transitions;
- ENOSPC: remote set/replace failures leave values and structure unchanged;
  a shortform set still works at zero free blocks; freeing space makes the
  same set succeed;
- attributes following mkdir/rename/rmdir, hard links, symlink unlink and
  rename replacement;
- data writes, truncate/grow and reflink on an inode with a remote attribute.

The independent oracle is `tests/tools/rw6d_xattr_probe.py` (own CRC32c,
hash, fork/leaf/node/remote/BMBT parser). `tests/tools/rw6d_format_assert.py`
requires shortform, leaf, node, a level-2 node, an attribute BMBT and remote
values in an oracle dump.

Local fixture and stress commands:

```powershell
build\tests\RelWithDebInfo\xfs_tests.exe --make-rw6d-fixture out\rw6d-windows.img
python tests\tools\rw6d_windows_mutate.py --exe build\src\RelWithDebInfo\xfswin.exe `
  --image out\rw6d-windows.img --manifest out\rw6d-windows.img.manifest.json `
  --work-dir out\rw6d-work --json out\rw6d-mutated.manifest.json
python tests\tools\rw6d_crash_windows.py --exe build\src\RelWithDebInfo\xfswin.exe `
  --image out\rw6d-windows.img --manifest out\rw6d-windows.img.manifest.json `
  --work-dir out\crash-rw6d --zip
python tests\tools\rw6d_enospc_windows.py --exe build\src\RelWithDebInfo\xfswin.exe `
  --image out\rw6d-full.img --manifest out\rw6d-windows.img.manifest.json `
  --work-dir out\rw6d-enospc
```

The Windows fixture is 1 KiB-block, rmapbt+reflink, and contains shortform,
single-leaf, node, level-2 node, remote and attribute-BMBT files plus
directory/symlink attributes. Linux verifies it with `xfs_repair -n` and a
kernel mount, so its shortform entries are checked against the kernel's 3-byte
entry format.

Linux fixtures are generated by `tests/scripts/make_rw6d_linux.sh` in both
reflink profiles. They use 4 KiB blocks (the writable policy requires one
block per directory block), contain all representations and a level-2 tree
(9000 long-name attributes with interleaved filler allocations) and are
checked by `xfs_repair -n` and the oracle before upload. The round trip is:

```text
linux-generate-rw6d              Linux 4 KiB fixtures, both profiles
windows-rw6d-roundtrip           reads every value; mutates every form
linux-verify-rw6d                repair + kernel check + Linux reverse mutation
windows-verify-rw6d-reverse      reads the Linux reverse image and re-mutates
linux-verify-rw6d-final          repair + kernel check of the final image
```

The Windows-only and crash/ENOSPC jobs:

```text
windows-rw6d-native              mutation/reverse on the 1 KiB fixture
windows-rw6d-crash               every set/remove/data/node/BMBT/unlink/rename point
windows-rw6d-enospc              fill, ENOSPC, shortform at zero free blocks
linux-verify-rw6d-windows        repair/mount of the 1 KiB fixture and results
linux-verify-rw6d-crash          replay every crash archive and compare the manifest
```

`linux-record-mkfs-defaults` records `mkfs.xfs -V`, plain default `xfs_info`/
`xfs_db` and the `-n parent=0` profile, which is the evidence behind
[DEFAULT_PROFILE.md](DEFAULT_PROFILE.md). The historical RW-6D fixtures
explicitly disable parent pointers because that milestone predates RW-6E; new
RW-6E fixtures use the plain modern default.

The crash matrix contains 66 archived images (set shortform/remote, replace
remote/local, remove local/remote, node split/shrink, BMBT growth, directory
attr, unlink and rename, each at every applicable crash point). Linux mounts
each recovered image and must see exactly the archived old or new manifest.

## RW-6E: parent pointers

```powershell
build\tests\RelWithDebInfo\xfs_tests.exe --make-rw6e-fixture out\rw6e-windows.img
python tests\tools\rw6e_parent_probe.py out\rw6e-windows.img --require-parent
```

`tests/unit/rw6e_tests.cpp` runs on real parent=1 images and ends each scenario
with a clean unmount, `CheckConsistency` and `VerifyParentPointers`:

- typed encode/decode/hash, name and value validation, self-parent refusal;
- create/mkdir/symlink/link/unlink/rmdir parent records;
- same-name hard links under different parents (the duplicate-key trap);
- same-directory and cross-directory rename, replace, no-op same-inode rename;
- directory move, `..` rewrite, parent link counts and inode reuse/generation;
- 600 hard links on a 1 KiB filesystem: shortform → leaf → node → attr BMBT,
  then unlink back to one record;
- parent pointers coexisting with user/trusted/security/ACL and remote xattrs;
- corruption detection: missing record and a stale generation produce a
  `CheckConsistency` failure and a non-clean audit;
- synthetic committed `ATTRI` PPTR_REMOVE without `ATTRD`: Windows recovery
  completes it and the record disappears;
- formatter feature bits and the ordinary writable policy.

The independent oracle is `tests/tools/rw6e_parent_probe.py`. It walks the
forward tree with the independent Python directory parser, enumerates allocated
inodes through the sparse-aware inobt parser, decodes every raw attr fork and
reimplements the parent hash. It prints the JSON fields consumed by CI:
`directory_edges`, `parent_pointers`, `missing`, `unexpected`,
`wrong_parent_generation`, `wrong_name`, `duplicate`, `dangling_parent`,
`non_directory_parent`, `stale_generation`, `wrong_dotdot`,
`link_count_mismatch`, `malformed`, `unreachable_with_parents`.

Linux harness:

```bash
sudo bash tests/scripts/qualify_rw6e_host.sh rw6e-host
SIZE_MB=1024 sudo bash tests/scripts/make_rw6e_linux.sh rw6e-linux
sudo bash tests/scripts/verify_rw6e_linux.sh rw6e-linux/rw6e.img \
    rw6e-linux/rw6e.manifest.json
```

`make_rw6e_linux.sh` runs plain `mkfs.xfs -f` (no parent=0), records the
version/features, mounts it, and creates the deterministic workload with 1000
hard links, same-name cross-parent links, renames, directory moves, symlinks,
Unicode/max-length names, xattrs/ACL and reflink+CoW. The verify script runs the
Python oracle, mounts through the real kernel, checks the manifest, and runs
`xfs_scrub` where available and `xfs_repair -n`. A host that cannot create or
mount `parent=1` is a hard failure, not a reason to weaken the evidence.

The hosted real-kernel jobs use GitHub's `ubuntu-24.04` image (kernel
6.17.0-1022-azure) and build xfsprogs 7.2.0 from kernel.org with
`tests/scripts/install_xfsprogs_7_2_0.sh`. They are not opt-in and do not need
a self-hosted or QEMU runner. See
[PARENT_POINTERS.md](PARENT_POINTERS.md).

## PERF-1 (I/O performance and lock model)

PERF-1 adds deterministic performance gates next to the correctness matrix.
They are not MB/s assertions and are safe on hosted runners:

```powershell
build\tests\RelWithDebInfo\xfs_tests.exe --filter=perf_
pwsh tests/perf/run_core_perf.ps1 -SmallFiles 1000 -OutDir out/perf
```

The `perf_*` tests assert:

- one 1 MiB read/write uses a small number of device calls, not one per 4 KiB
  block;
- adjacent physical extents coalesce on the in-place fast path and a misaligned
  overwrite preserves the bytes outside the requested range;
- four independent inodes overlap in the core and at the device, while the
  same inode remains serialized; concurrent appends resolve EOF correctly;
- preallocation keeps EOF unchanged and reads as zero;
- deferred timestamps are visible immediately and are committed by `Flush`;
- a warm directory enumeration is served from cache and a 2000-file
  create/unlink loop does not miss the directory cache per operation;
- a real `ImageBlockDevice` performs concurrent positioned I/O and reads back
  every range.

`xfswin_perf` writes `perf.json`/`perf.txt`; the `windows-perf-smoke` job in
`ci.yml` uploads them.
The A/B runner and the mounted WinFsp layer are documented in
`tests/perf/README.md`; `run_mounted_perf.ps1` needs the WinFsp runtime and
optionally DiskSpd. It exercises ordinary `Remove-Item -Force` (POSIX-delete
plus the read-only attribute transition), mmap, 5000-entry directories and
concurrent writers, then runs `xfswin check`.
The measured baseline, ratios and remaining bottlenecks are recorded in
`docs/PERFORMANCE.md`; the lock hierarchy is in `docs/LOCKING.md`.

All existing RW-0..RW-6E crash, recovery and Linux-oracle jobs remain hard
gates. A performance change that weakens them is rejected even if the
deterministic counters improve.

## DEV-1 (Windows block device lifecycle)

Portable tests (`--filter=device_`) cover:

- geometry acceptance/rejection (512/512, 512/4096, 4096/4096, bad powers of
  two, inconsistent alignment offsets, non-sector-multiple sizes);
- overflow-safe request bounds and alignment arithmetic;
- the write-eligibility matrix (image, virtual, removable, fixed, volume,
  unknown; system/pagefile/offline/read-only; volume ownership);
- Windows error classification and terminal-state rules;
- cache-mode and fault-plan parsing;
- `ImageBlockDevice` lifecycle (open/write/flush/read/close, repeated close,
  write after close) and 64-bit offsets on a 3 TiB sparse image, including a
  request straddling the 2 TiB boundary;
- the device concurrency matrix on the image backend: Read+Read, Read+Write,
  Write+Write, Write+Flush, Read+Close, Write+Close and Flush+Close, with a
  start gate so the lock interaction is exercised (the Windows raw backend
  uses the same `lifecycle_mutex_ -> flush_barrier_` order).

Virtual-device evidence is produced by the three CI jobs above and recorded in
`docs/DEV1_QUALIFICATION.md`. Removable-media hardware evidence is a separate,
manual qualification recorded in
[`docs/DEV1_REMOVABLE_QUALIFICATION.md`](DEV1_REMOVABLE_QUALIFICATION.md).
Passing unit tests or VHD jobs does not prove removable-device behavior or
change the fixed physical-disk write decision.

### DEV-1R: manual removable-media qualification

The hardware procedure is opt-in and destructive. It is pinned to the confirmed
`PhysicalDrive2` candidate, requires an elevated PowerShell 7 terminal, WinFsp,
an explicit expected size and serial, and exact case-sensitive erase
confirmation. The expected size must match `Get-Disk` and xfswin exactly;
`Win32_DiskDrive.Size` is CHS-derived on some USB bridges and is accepted only
within one CHS cylinder, with the difference recorded. The format phase erases
the complete device. Review the identity
block before entering `ERASE PhysicalDrive2`; keep the executable and artifacts
off the target disk. System/pagefile refusal, identity rechecks, no
auto-selection and the existing fixed-disk refusal remain in force. Every
destructive CLI open also carries `--expect-serial`, `--expect-stable-id` and
`--expect-size`, and the backend compares them with the freshly probed device
before locking a volume or writing. Do not treat script preparation as a test
result.

From the repository root, after building the WinFsp-enabled executable, the
Windows run is:

```powershell
pwsh -File tests/scripts/qualify_removable_windows.ps1 `
  -PhysicalDriveNumber 2 `
  -ExpectedSize 64160400896 `
  -ExpectedSerial AA00000000000489 `
  -Xfswin build-winfsp\src\RelWithDebInfo\xfswin.exe `
  -MountPoint Z: `
  -Phase all `
  -RemovalScenario all `
  -ArtifactDir C:\temp\xfswin-removable-qualification
```

The `all` phase runs policy preflight, raw self-test and fault/cache matrices,
whole-device format, WinFsp file operations, removal scenarios (`idle`, `read`,
`write`, `flush`) with reinsertion checks, and then records a pending Linux
handoff. Exit code 2 at that handoff means the external oracle remains pending.
Other phases (`preflight`, `raw`, `format`, `winfsp`, `removal`, `oracle`) are
available for controlled continuation; phases that require a preformatted
filesystem run prerequisite checks. Every destructive step rechecks identity.
The script is pinned to `PhysicalDrive2` and never follows a replacement disk
number.

After Windows completes, attach the same device to the Linux host and determine
its current block path independently. The Linux verifier accepts only an
explicit block device or raw filesystem image and the semantic manifest v1
written by the Windows script:

```bash
sudo bash tests/scripts/verify_removable_linux.sh \
  --device /dev/disk/by-id/REPLACE_WITH_VERIFIED_DEVICE \
  --manifest /path/to/removable-semantic-manifest.json \
  --artifacts /path/to/removable-linux-artifacts
```

For an image copy, replace `--device <path>` with
`--image /path/to/raw-filesystem.img`. Device mode validates the manifest and
the live target identity and safety state before it creates the artifact
directory, refuses an artifact path inside a mounted target filesystem, and
repeats the read-only identity preflight before each tool that reopens the
device. Image mode validates its size, copies it to a work image, then uses a
loop mount. Both modes run the independent raw probe, Linux semantic checks and
mutation, scrub when supported, clean unmount, log check and two read-only
`xfs_repair -n` checks. The wrapper refuses any `xfs_repair` invocation without
`-n`; a recognized unsupported-kernel scrub result is recorded as skipped and
the overall run remains incomplete.

The Windows script keeps its operational run record in `manifest.json` and
writes the Linux input as `removable-semantic-manifest.json`. The semantic
manifest is generated from the final on-disk tree after the requested phases
(`winfsp` or `all`): it hashes every regular file, records the retained
truncate, rename, hardlink and xattr evidence, and carries the expected device
identity. Archive it with the run record and the Linux artifacts. The hardware
run and Linux VM phase both passed on 2026-11-01 for the one tested device; see
[DEV1_REMOVABLE_QUALIFICATION.md](DEV1_REMOVABLE_QUALIFICATION.md).

## RW-STABLE-1: supported read-write qualification

The contract itself is [RW_STABILITY.md](RW_STABILITY.md). Two focused tools
back the graduation claims:

* `tests/tools/rw_stable_refusal_matrix.py` patches one superblock field at a
  time into an unsupported profile/geometry, recomputes the superblock CRC,
  runs a mutation with `--rw`, and requires a non-zero exit plus an unchanged
  whole-image SHA-256. The same run proves an unpatched control copy and
  copies patched to `sb_logsunit` 0 and 1 accept the mutation. It covers metadir, zoned, zone-gaps, needs-repair, unknown
  incompatible/read-only/log bits, quota flags and inode, realtime, asciici,
  ftype=0, 4K sectors, a real log stripe unit (4096; 0 and 1 mean "none" and
  are accepted), `dirblklog != 0`, external log and inconsistent inode
  geometry.
* `tests/scripts/verify_rw_alias_windows.ps1` starts from two byte-identical
  images and runs the same namespace/data/xattr/reflink/CoW/fallocate/truncate
  workload through `--rw` and the deprecated `--rw-experimental` alias. It
  compares names, modes, link counts, sizes, extent counts, symlink targets,
  xattr values and content hashes, and asserts the deprecation warning appears
  only for the alias. `tests/scripts/verify_rw_alias_linux.sh` then runs
  `xfs_repair -n`, a read-only kernel mount and the recorded content hashes on
  both images.

The `rw-stable-qualification` job is the aggregate gate. It runs no filesystem
code; it requires the writer, sanitizer, concurrency, stateful, crash,
recovery, ENOSPC, WinFsp, automount, VHD and Linux-oracle jobs listed in
[RW_STABILITY.md](RW_STABILITY.md#11-evidence-ledger) to succeed. A red
aggregate is a `NOT READY` decision, not a flaky retry.
