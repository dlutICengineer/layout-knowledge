Independent publication review: SST12 physical layout / native MPP / PEX

Artifacts here are helpers and a reviewed execution plan. They have not been
executed remotely. Final native geometry, PV and extracted views must be ready
before the root agent invokes any canonical publication.

Canonical mapping in USB_TX_HW:
  INVX192_ulvt/layout_MPP_STAGE -> layout_SST_LVS2
  PRE_DRV/layout_RECT_STAGE -> layout_OPT_DRV
  SST_DIFF_GROUPS/layout_RECT_STAGE -> layout_LVS7
  4_tap_FFE_FIR/layout_RECT_STAGE -> layout_POWER
  PRE_DRV/calibre_RECT_STAGE -> calibre_OPT_DRV
  SST_DIFF_GROUPS/calibre_RECT_STAGE -> calibre_LVS7
  4_tap_FFE_FIR/calibre_RECT_STAGE -> calibre_POWER

The SST12 inverter child has the same physical OD/M1/CO as its predecessor;
the purpose of copying it is to preserve native editable MPP metadata. The
two driver child instances must point to layout_SST_LVS2 in the final view.
Do not leave them pointing at layout_MPP_STAGE or delete their live master.

Deficiencies in reusing SST11 prepare_publish.py unchanged:
  1. It does not publish/rebind the generated inverter child.
  2. Geometry signatures do not prove editable MPP parameter preservation.
  3. It checks each target lock as it reaches it, so an already locked later
     target could leave a partially published group.
  4. Its PRE extracted-view non-existence assertion is now obsolete: that
     canonical view exists and must get the same lock/backup treatment.
  5. Expected counts and old fixed hashes in the script are SST11-specific.
     They must not be reused for SST12 or treated as proof of final PV.

Recommended order:

1. Final signoff/freeze (no canonical writes):
   Require the exact final PEX dataset and actual final physical export for
   each view. Require LVS CORRECT and DRC zero geometric violations; the two
   existing reminder names may remain. Freeze stage OA hashes and PV/PEX
   hashes after final edits. Reject stale reports from drv_rect/drv_fixed if
   a subsequent guard-corner or route change happened after those reports.
   Require extracted stage netlist validation already complete.

2. Preflight ALL seven existing canonical targets, before the first update:
   Use s12PubEditLockCheck(cell view) for each. It uses OA append-mode locking,
   closes without saving, never deletes/steals a lock. If any target is held
   by the user's editor, stop publication; all staging work is retained.
   The later native dbCopyCellView must still respect OA lock acquisition:
   the preflight is not permission to override a new lock acquired meanwhile.
   Do not replace live OA files via shell copy/rename or remove .cdslck files.

3. Back up every old target before publishing anything:
   backup_canonical.py backup writes only beneath
     /home/hyjiang/.../sst12_20261125/publish/canonical_before/
   It copies all regular view files, excluding locks, verifies every copied
   hash and source hash, and refuses an existing backup destination. The
   JSON manifest is marked COMPLETE only after all seven views are backed up.
   Run verify-live immediately before copying to detect concurrent edits.
   Stage and canonical hash preconditions must be included in the root's
   launch script. Do not silently overwrite a changed canonical snapshot.

4. Publish child first using native dbCopyCellView:
   Copy INVX192_ulvt/layout_MPP_STAGE to layout_SST_LVS2.
   Reopen the new canonical child read-only and verify both native geometry
   identity and s12PubAssertRods(dst,src,16). Child subparts must remain real
   MPP data after close/reopen, not just flattened matching polygons.

5. Publish physical top views:
   Copy PRE and FFE stage to their canonical views; compare exact signatures
   and shared native masters as in SST11.
   Copy driver stage to layout_LVS7, then open destination append and call
   s12PubRetargetChild(dst). This first checks canonical child geometry and
   MPP identity against the stage child, then rebinds the two native headers.
   Save, close and reopen driver. Compare normalized signatures using
   s12PubAssertNormalizedCopy(dst,src); the only allowed normalization is
   INVX192_ulvt/layout_MPP_STAGE -> layout_SST_LVS2.
   Check the two driver MPPs with s12PubAssertRods(dst,src,2).
   Invoke s12PubAssertNoStageRefs on every canonical physical view.

6. Publish the three extracted views:
   Use native copy; verify instance and terminal counts against the NEW
   release_*/expected.json records, and gnd! global status plus exact ground
   cap count. Do not reuse SST11 counts. Preserve the user original PRE
   calibre view; target only calibre_OPT_DRV.
   Run createNetlist against each canonical extracted view (no simulation),
   then compare native PEX resistor/capacitor edge values and physical device
   properties, as in the previous validated flow. A successful import alone
   is not a completed extraction publication check.
   Invoke s12PubAssertNoStageRefs for extracted hierarchies as well.

7. Final close/reopen and cleanup gate:
   Verify final native MPP checks, canonical native netlists and backup hashes.
   Retain raw backups and validation artifacts under the user's home.
   Only then remove this task's staging views after scanning final hierarchy
   references. Keep canonical INVX192_ulvt/layout_SST_LVS2 and the previously
   published LATCH_3STATE_lvt8/layout_REDUNDANT dependency.
   If publication fails halfway, keep stages and backups, report the exact
   per-view state. Do not auto-restore a canonical view that a user may now
   have opened; recovery must observe OA locks and the saved hash manifest.

Native helper load order:
  Existing sst8 signature helpers (from SST11 publish prefix)
  publication_helpers.il
  publication_signatures.il

ROD signatures compare the stable master path data, segment count, master
choppability, chop holes, subshape/subpart counts, and every subpart's saved
field/value pairs after removing the volatile rodMPPSubpart identifier.
ROD checks run after reopening. This verifies that U-shaped wide subpaths
and the selective single-row chop remain editable definition data.

Static validation performed locally:
  Python AST parse and SKILL delimiter/string balance PASS.
  Native runtime behavior of these publication helpers remains to be verified
  by the root agent; they intentionally contain no canonical copy/save calls.
