SST guard MPP conversion plan (local analysis; no remote writes by this agent)

Reference read from actual server export:
  USB_TX_HW/INVX4_lvt/layout_LVS, sst12_work/inspect/inv4_objects.txt and rod.txt.
  Actual name is INVX4_lvt, not INV4_lvt.
  Master path: OD 0.23 um. M1 enclosure 0. NP/PP width 0.29.
  CO: 0.04 x 0.04, two rows at +/-0.065 um.
  VDD reference also has an NW subpath; existing SST full NW fills must stay.
  Real reference ROD has subParts and subShapes, not a figure group.

Native SKILL source: sst12_work/docs/rod_chap1.html, rodCreatePath and rodCheckMPPs.
  rodCreatePath width is scalar, not per segment.
  rodAddMPPChopHole accepts centerline points and chops selected whole subparts;
  it is not an arbitrary polygon/layer-specific clipping substitute.

Selected current-layout solution:
  Two true 0.23 um closed MPPs, VDDQ and DVSS. No overall DVSS outer ring.
  P inner center x=2.825, outer center x=5.58, y=-30.02..30.02. N mirrored.
  This keeps resistor-facing OD boundary at abs(x)=2.71 and grows into the
  current dummy-device corridor. The old 0.11 restriction in stage6 source
  comments predates current dummy placement; it does not prove infeasibility.
  Current static clearance: new OD to dummy OD 0.135; to dummy PO 0.21 um.
  Guard NP/PP to opposite implant is 0.04 um: real foundry DRC must decide.
  Top M1/M2 distinct-net wires have >=0.495 um from the new edge in this region.

Existing OD/M1/implant/CO ring shapes are replaced by MPP master/subparts.
All M2 rails, standard vias, high-layer power feeds, full NW fill, device
implant fills, source/body access rectangles stay. M2 can later be included
as another enclosure subpath, but this plan deliberately preserves it.

Generated child that must also be converted:
  USB_TX_HW/INVX192_ulvt/layout_SST_LVS2, referenced twice in SST_DIFF_GROUPS.
  Eight inverter rows, two horizontal body bands each: 16 true MPPs in child,
  32 physical instances across the top. Each band stays 1.67 x 0.23 um and
  retains exactly 26 COs. Do not modify the user's original layout view.
  NW fills, M2, all vias and PP bridges remain unchanged.

Files:
  inventory.py / inventory.json: pre-sst11 native guard inventory.
  prepare_ring_plan.py: deterministic generation of helper and selectors.
  ring_plan.json: exact delete selectors and new guard parameter plan.
  mpp_build.il: helper-only; no open/save/exit or remote operations.

Native probe usage (caller opens empty task-owned probe view):
  load(".../mpp_build.il")
  s12MppCreateTop(cv) or s12MppCreateChild(cv)
  s12MppCheck(cv s12MppTopNames fp) or s12MppCheck(cv s12MppChildNames fp)

Stage conversion usage (caller owns stage and rollback):
  s12MppReplaceTop(cv) removes exactly 2962 old guard figures.
  s12MppReplaceChild(cv) removes exactly 464 old body-band figures.
  Selectors validate all figures first; all creation remains native rodCreatePath.
  Top ring four subparts: M1 enclosure, implant enclosure, two CO rectangle sets.
  Child four subparts: same; full NW is deliberately not converted to a ring.

Before publishing:
  Validate native probe CO spacing/grid/corner behavior. Current top template
  uses minimum gap, 0.09 um cut edge spacing, conservative 0.16 corner offsets.
  Re-export actual native shapes and check no residual standalone guard COs.
  Save, close, reopen and re-run s12MppCheck, check parameter lists survive.
  Run foundry DRC and LVS; do not claim DRC pass from static spacing alone.
  Keep common ± geometry and preserve all guard electrical domain assignments.

NATIVE VALIDATION UPDATE:
  The first template's repeated centerline start/end was rejected by ROD-2010.
  The successful native implementation is native_validated_mpp_build.il,
  copied from mpp_seam/mpp_build.il after save/reopen + rodCheckMPPs passed.
  Do not rerun the original prepare_ring_plan.py as a final release generator:
  its closed duplicate-point template and linear lookup predate native fixes.
  The validated master uses an open five-segment centerline with a 0.23 um
  midpoint seam, endType variable, beginExt=endExt=0.115 um. The physical
  OD/M1/implant ring is closed; all pieces remain one real MPP.
  Selector hash indexing replaces O(2962 * all cell shapes) repeated searches.

Independent readback audit from mpp_seam:
  native_mpp_audit.json: two closed rings, one interior hole each; 1918 CO/ring,
  0.04 um square cuts, 0.09 minimum gap, 0.03 OD/M1 enclosure, implant full
  0.03 coverage. 16 child bars each have 26 CO; 5 nm grid checks pass.
  native_mpp_identity.json: P/N guard CO sets exactly mirrored in x (zero
  symmetric difference). Child OD and M1 union unchanged to roundoff;
  all 416 child COs exactly unchanged (XOR=0).
  Top guard COs are not individually mirror-exact about y=0: endpoint/segment
  placement creates maximum 0.18 um contact-pattern Hausdorff distance. This
  is separate from conductor symmetry and is not claimed electrically equal.
  Foundry DRC/LVS and parent audits remain required for publication.
