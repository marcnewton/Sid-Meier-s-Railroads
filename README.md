fix(TrackRenderer): eliminate D3DPOOL_MANAGED VB/IB hoarding, reaper lockout, and 2 GB VA cap

Fixes out-of-memory crashes in Sid Meier's Railroads! (v1.100, build 61333)
that rapidly occur on bridge-heavy maps due to resource retention and a
permanent reaper lockout bug in TrackRenderer::Reap (0x006aec30).

Root cause:
- TrackRenderer::AllocVB (0x006ae430) and AllocIB (0x006ae5b0) allocate
  D3DPOOL_MANAGED buffers (which maintain system-RAM backing copies in the
  32-bit process address space) and only reuse freed buffers with an exact
  rounded byte-size match. Variable-length multi-mesh bridge spans rarely
  hit exact reuse buckets compared to uniform ground track pieces.
- TrackRenderer::Reap never called Release() on unreferenced VBs/IBs until
  the free-stack top dropped from 0x1fff to 0x1000 (hoarding up to 4,095
  live D3DPOOL_MANAGED VBs and 4,095 IBs).
- The compaction/release trigger used exact equality (== 0x1000 for VB/IB
  at 0x006aee98 / 0x006aef87, == 0x5555 for ConstSets at 0x006af046) and
  left released state-9 slots on the free stack without raising the stack
  top. Once filled without 0xffff holes, the next freed buffer decremented
  the stack top past the threshold (e.g. 0x0fff), permanently locking out
  Release() and compaction and eventually underflowing the free stack.
- RailRoads.exe lacked IMAGE_FILE_LARGE_ADDRESS_AWARE, capping virtual
  address space at 2 GB on 64-bit Windows.

Changes (in-place binary patches to RailRoads.exe):
- 0x006aee57..0x006aef43 (VB sweep): immediately Release() unreferenced
  (state == 2) vertex buffers, clear vb_ptrs, mark state = 9, and rebuild
  vb_free_stack (0x00a9c158) hole-free from vb_free_top = 0x1fff downward.
- 0x006aef44..0x006af027 (IB sweep): same immediate Release() and hole-free
  free-stack rebuild for index buffers (ib_ptrs 0x00a90158, ib_free_stack
  0x00a80158).
- 0x006af028..0x006af0b4 (ConstSet sweep): rebuild the ConstSet free stack
  ([esi+0x58930]) hole-free from 0x7fff downward each reap, preventing
  == 0x5555 lockout and underflow.
- PE header (0x14e, 0x190..0x191): set IMAGE_FILE_LARGE_ADDRESS_AWARE
  (Characteristics 0x010f -> 0x012f) and updated PE CheckSum
  (0x00754e1f -> 0x0075d9f4, validated via imagehlp!CheckSumMappedFile).
