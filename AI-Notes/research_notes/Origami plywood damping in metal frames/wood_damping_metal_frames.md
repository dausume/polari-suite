# Wood-based damping in stiff metal frames: values, placement, precedents, modelling

Researcher notes, 2026-12-11. This was a short pass of about 17 tool calls, so coverage is uneven. Every number below comes from the cited source. Numbers I could not find are listed under Gaps and are not estimated. Licence and access are given for each source where I confirmed them.

Notation: loss factor η ≈ tanδ ≈ 2ζ (ζ = damping ratio) ≈ δ/π (δ = logarithmic decrement) ≈ 1/Q. These conversions hold only for light damping.

## 1. Damping values: wood, plywood, cork and bamboo compared with steel, aluminium and cast iron

### Takeaway
Along the grain, dry wood has a damping ratio of about 0.003–0.009 (η about 0.006–0.018). That is roughly 5–30× steel (η about 0.0006–0.001) and 15–90× aluminium alloy (η about 0.0002–0.0004). Cast iron is η about 0.0012–0.0017. Wood damping rises with moisture content, above about 6–10 % MC. It is higher across the grain than along it, and it rises steeply near the lignin softening temperature: η reaches 0.11–0.14 at about 80 °C in water-saturated wood.

### Cited Findings
**Metals (loss factor η, material, from a handbook table quoted in an open article)**
- Cast iron η = 1.2×10⁻³ to 1.7×10⁻³. Steel η = 6.0×10⁻⁴ to 1.0×10⁻³. Al alloys η = 2.0×10⁻⁴ to 4.0×10⁻⁴. Mg alloys η = 1×10⁻³ to 1×10⁻². CFRP (UD) η = 1.5×10⁻³ to 3×10⁻³. Al foam η = 4×10⁻³ to 1×10⁻². This is Table 2 of Aggogeri F., Borboni A., Merlo A., Pellegrini N., Ricatto R., "Vibration Damping Analysis of Lightweight Structures in Machine Tools", *Materials* 10(3):297, 2017, doi:10.3390/ma10030297. Licence CC BY 4.0 — [PMC5503333](https://pmc.ncbi.nlm.nih.gov/articles/PMC5503333)
- A different secondary figure, from a constrained-layer damping (CLD) industry paper: "steel ... about 0.001 ... aluminum ... about 0.006 ... gypsum wallboard about 0.03". This aluminium value is about 15–30× the Aggogeri table value. It probably describes a structure or plate rather than the bare alloy. Treat it as an outlier. Source: Schowtjak/Yuan, PSTC paper. Access: free PDF, licence not stated — [PSTC](https://pstc.org/wp-content/uploads/2025/05/Quan-Yuan.pdf) (snippet only, not read in full)

**Wood, measured**
- Spruce (*Picea abies*), 200×20×20 mm free bending, first three modes, first mode about 2.8 kHz, 22 °C. Damping ratio ζ (envelope fit / wavelet):
  - At 7.2 % EMC: 0.0064 / 0.0057 radial and 0.0057 / 0.0048 tangential.
  - At 19.1 % EMC: 0.0090 / 0.0065 radial and 0.0063 / 0.0060 tangential.
  - Damping dips first, then rises with MC. Higher modes damp more: the ratio of mode 3 to mode 1 is 1.42 radial and 1.72 tangential.
  - Source: Merhar M., "Identification of Damping of Spruce Wood (Picea abies) under Various Levels of Moisture Content Using Time-Scale Decomposition", *Polymers* 16(10):1313, 2024, doi:10.3390/polym16101313. Measured. CC BY 4.0 — [PMC11125050](https://pmc.ncbi.nlm.nih.gov/articles/PMC11125050/)
- Literature values quoted in the same paper:
  - Buchelt et al.: spruce tanδ 0.00734 / 0.00642 / 0.00736 / 0.0095 at 3.2 / 7.8 / 11.6 / 16.9 % EMC.
  - Brémaud & Gril: spruce ζ 0.0042 at 12 % EMC.
  - Mania & Skrodzka: spruce at 9.5 % MC, ζ 0.0047 / 0.0048 / 0.0060 for modes 1–3.
  - Source: [Merhar 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11125050/) (secondary for these values)
- Csoka (2003) measured logarithmic decrement from −20 to 90 °C and from 0 to 100 % MC. He found that excitation frequency had little effect on the decrement, while temperature and MC had a significant effect. Source: FAO AGRIS record "Damping characteristics of wood". Abstract only — [AGRIS](https://agris.fao.org/search/en/records/647242432c1d629bc9790cd9)
- Green (water-saturated) wood across the grain, tested by DMA from 0–95 °C at 5 mHz–10 Hz:
  - At 1 Hz, the tanδ peak is 0.135 at 78 °C for oak and 0.108 at 83 °C for beech.
  - The tanδ peak and the internal friction are higher in the tangential direction than the radial direction.
  - Compression wood of spruce has tanδmax about 1.4× that of normal wood.
  - Away from the peak, the plotted tanδ curves run about 0.02–0.06.
  - Source: Placet V., Passard J., Perré P., "Viscoelastic properties of green wood across the grain measured by harmonic tests in the range of 0 °C to 95 °C. Hardwood vs. softwood and normal wood vs. reaction wood", arXiv:0906.3614. Measured. Open preprint, licence not checked — [arXiv](https://arxiv.org/abs/0906.3614)
- Grain direction: in Chinese fir, the direction parallel to the grain has a higher dynamic modulus and a lower logarithmic decrement δ than the direction perpendicular to it. Source: search snippet from a BioResources article — [BioResources](https://bioresources.cnr.ncsu.edu/?p=1420) (not read in full)
- Sorption history: in maple and red oak, dynamic MOE and δ differ depending on whether the wood was conditioned by adsorption or by desorption. Source: *Forest Products Journal* 62(3):171. Access paywalled or unclear — [FPJ](https://fpj.kglmeridian.com/downloadpdf/view/journals/fpro/62/3/article-p171.pdf)
- Along-grain loss tangent of about a hundred spruce specimens: Obataya E., Ono T., Norimoto M., "Vibrational properties of wood along the grain", *J. Mater. Sci.* 35:2993–3001 (2000). I could not read the values (paywalled) — [Springer](https://link.springer.com/article/10.1023/A:1004782827844)

**Plywood and wood panels**
- McIntyre & Woodhouse measured the elastic constants and the Q-derived damping constants of free-edged orthotropic plates, including a plywood plate. Access: IOA PDF, free — [IOA](https://www.ioa.org.uk/system/files/publications/ME%20MCINTYRE%20J%20WOODHOUSE%20MEASURING%20THE%20ELASTIC%20AND%20DAMPING%20BEHAVIOUR%20OF%20FLAT%20ORTHOTROPIC%20PLATES.pdf) (values not extracted)
- Petřík, Lepšík & Fiedler (2016, *Vibroengineering Procedia*) estimated the loss factor of plywood panels from T60 decay in 1/3-octave bands. Loss factors are larger below 200 Hz, and results depend on where the accelerometer is placed. Open — [Extrica](https://extrica.com/article/18680)
- Guan et al. (2016, *BioResources* 11(2):4593) tested full-size wood composite panels. Plywood had the lowest loss modulus of the panel types tested. Open access — [BioResources PDF](https://bioresources.cnr.ncsu.edu/BioRes_11/BioRes_11_2_4593_Guan_ZHZF_Meas_Dynamic_Viscoelasticity_Wood_Comp_Vibration_Method_9199.pdf)

**Cork**
- Agglomerated cork was characterised for vibration damping by several methods (Young's modulus, storage modulus, loss factor), and the authors describe composition cork as a light, well-damped sandwich material. Source: *J. Mater. Sci.* 2010, doi:10.1007/s10853-010-4356-0. Paywalled; values not extracted — [Springer](https://doi.org/10.1007/s10853-010-4356-0)

### Inferences
- In this research, wood is a moderate damper (η about 0.01) and not a viscoelastic damping polymer: CLD cores typically run η about 0.3–1 at their design temperature. That polymer figure is background and was not sourced in this pass. Wood's real value is about 10× the damping of steel together with useful stiffness. It is a "lossy stiff" material, not a soft core.
- Near the lignin and hemicellulose softening temperature, wet wood reaches η about 0.1. For machine use, the 20–40 °C dry regime (η about 0.006–0.02) is the relevant one.

### Gaps
- I did not retrieve the Wood Handbook (FPL-GTR-190/282) chapter 5 damping section. The FPL server returned HTTP 502, so I have no public-domain handbook values.
- I found no sourced numeric loss factor for plywood, cork (agglomerated or natural) or bamboo. The values are in the papers listed above but were not extracted.
- I found no sourced, single-source side-by-side table of wood and metals.

## 2. Constrained-layer and free-layer damping: theory, parameters, and wood or cork as a layer

### Takeaway
CLD works by shear in a soft lossy core held between the base structure and a stiff constraining layer. RKU theory (Ross, Kerwin and Ungar) is the standard predictor. The modal strain energy (MSE) method with FE is the general tool. I found cork used as a CLD and particulate layer in composites, but no measured study of wood veneer or plywood as a CLD or constraining layer on steel.

### Cited Findings
- Constraining layers: aluminium is the usual choice. On a steel plate, the system loss factor rises with constraining-layer stiffness only up to a saturation point, at about 0.5 mm for a steel constraining layer. The same source cites the RKU model as the predictive approach for laminated panels — [Schowtjak/Yuan, PSTC](https://pstc.org/wp-content/uploads/2025/05/Quan-Yuan.pdf)
- An experimental comparison of RKU and FEA (Schultze, Virginia Tech thesis, 1992) found good agreement on trends. Absolute loss-factor prediction was only fair, which the author attributes partly to the difficulty of characterising viscoelastic properties. Open thesis — [VTechWorks](https://vtechworks.lib.vt.edu/handle/10919/44741)
- MSE was applied with FE (NASTRAN) to compute loss factors of a CLD plate by Everstine & Marcus, 1985 NASTRAN Users' Colloquium. NASA NTRS, US public domain — [NTRS 19850017578](https://ntrs.nasa.gov/citations/19850017578)
- A US Navy-era report on CLD of thick aluminium plates evaluates MSE as a design tool. DTIC, public release — [ADA226556](https://apps.dtic.mil/sti/html/tr/ADA226556/index.html)
- Parfitt extended RKU to segmented treatments. Search snippet of a Sattinger paper — [IIT PDF](https://digital2.library.iit.edu/files//original/b2383abc37d2928c35b6ef35f0a2a0a0385aeddc.pdf)
- Cork has been used as a single constrained layer and as particulate filler in carbon–epoxy. Damping (loss modulus) rose at the first four natural frequencies, and the particulate hybrid did not noticeably reduce stiffness. Blacklock et al., ECCM 2016 — [Northumbria portal](https://researchportal.northumbria.ac.uk/en/publications/hybrid-cork-polymer-composites-for-improved-structural-damping-pe/)
- Cork as a viscoelastic layer in fibre laminates: layer thickness, its position in the laminate, the number of layers and the stacking sequence all affect the loss factor, and natural frequencies shift. University of Beira Interior thesis — [CORE](https://core.ac.uk/download/303996211.pdf)
- Cork inserts in aluminium honeycomb sandwich panels add little strength but can greatly improve damping (FE study) — [Oxford Brookes RADAR](https://radar.brookes.ac.uk/radar/file/9ee4e448-9ec6-4da9-b9fa-9833c712505d/1/fulltext.pdf)
- US patent 11897234 tested its composite with a modified Oberst beam (ASTM E756) against a 15 mm plywood panel and a plywood/cork/plywood article. This confirms that plywood/cork laminates are used as damping benchmarks. Patent, public record — [USPTO](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11897234)
- The theory of add-on viscoelastic layers on beams is covered in Sankar's 1990 paper on add-on viscoelastic layers for composite beams. Free PDF — [UF](https://mae.ufl.edu/~sankar/Publications/PDFArticles/1990/Damping%20and%20Vibration%20Control%20of%20Unidirectional%20Composite%20Beams%20Using%20Add-On%20Viscoelastic%20Materials.pdf)

### Inferences
- Cork, with its low shear modulus and moderate η, fits the CLD core role. Wood veneer or plywood, which is stiff with η about 0.01, fits better as a constraining layer or as a stiff lossy free layer. A plywood–cork–steel stack (wood constraining, cork core) is the obvious wood-based CLD. It is unproven: I found no measured result.
- An optimum shear parameter exists. If the core is too stiff (for example, a rigid glue line between wood and steel) there is no shear strain. If it is too soft, there is no coupling. A rigid epoxy bond of plywood to steel therefore behaves mostly as a free layer.

### Gaps
- I did not retrieve the original RKU equations or the definition of the shear parameter (Ross, Ungar & Kerwin 1959, ASME colloquium) from an open source in this pass.
- I found no measured data on wood or veneer as a constraining layer on metal.

## 3. Joint (interface) damping in bolted structures, and wood or fibre interlayers

### Takeaway
In assembled metal structures, joints usually dominate damping. One machine-tool source puts material damping 10–100× smaller than joint damping, and bolted frames show roughly double the damping of welded frames. I found no measured study of wood or fibre interlayers in metal joints, so the cost in stiffness is unquantified.

### Cited Findings
- Beards (1973, IOA) treats frictional damping in joints as the dominant source of energy dissipation in bolted structures. A later summary states that his experiments showed joint damping much larger than material damping. Free PDFs — [Beards, slip in joints](https://www.ioa.org.uk/system/files/publications/CF%20BEARDS%20THE%20DAMPING%20OF%20STRUCTURAL%20VIBRATION%20BY%20SLIP%20IN%20JOINTS.pdf); [Beards, controlled slip](https://www.ioa.org.uk/system/files/publications/CF%20BEARDS%20THE%20INCREASE%20OF%20STRUCTURAL%20DAMPING%20BY%20CONTROLLED%20SLIP%20IN%20JOINTS.pdf)
- Measured comparison of bolted and welded joints:
  - Welded-joint beam structure: ζ = 1.2–2.2 %.
  - Bolted-joint structure: ζ = 2.2–5.3 % (about 2.5×).
  - Design values quoted for steel buildings: welded or friction-bolted 3 %, bearing-bolted 5 %.
  - Source: Irvine T., "The damping characteristics of bolted and welded joints", summarising Sandia tests. Free PDF — [Irvine](https://cdm.ing.unimo.it/dokuwiki/_media/wikipaom2017/tom_irvine_damping_in_bolted_and_welded_joints.pdf)
- The microslip mechanism: small regions of the interface slip while the parts do not move relative to each other at the macro level — [Irvine](https://cdm.ing.unimo.it/dokuwiki/_media/wikipaom2017/tom_irvine_damping_in_bolted_and_welded_joints.pdf). Sandia reports are US government and open — [OSTI 769057](https://www.osti.gov/servlets/purl/769057), [OSTI 810683](https://www.osti.gov/servlets/purl/810683)
- Dissenting finding: a DTIC report concludes that interface slip plays a minor role, and that damping in such bolted joints comes mainly from relative motion normal to the surfaces. Public release — [DTIC AD0607257](https://apps.dtic.mil/sti/tr/pdf/AD0607257.pdf)
- Machine tools: the inner damping of the material is 10–100× smaller than the effect of joints. For a steel–composite hybrid part, damping improved much less once the part was mounted in an assembly, so interface damping matters — [Kulisek et al., CTU/RCMT](https://yadda.icm.edu.pl/baztech/element/bwmeta1.element.baztech-ad35a070-5200-4d7d-a7a6-c9055ccae232/c/KULISEK.pdf) (snippet only; the primary PDF link returned 404). Related CTU paper: [STC 2013](https://stc.fs.cvut.cz/history/2013/sbornik/papers/pdf/2610.pdf)
- A review of experimental energy dissipation in bolted frictional interfaces is available as a free PDF — [PoliTo IRIS](https://iris.polito.it/bitstream/11583/2989048/2/Experimental-studies-on-the-energy-dissipation-of-bolted-structures-with-frictional-interfaces-A-reviewFriction_compressed.pdf) (not read in full)

### Inferences
- A wood interlayer in a clamped metal joint puts a compliant, creeping element in series with the load path. Wood's transverse modulus is far below steel's, so joint stiffness falls. Under bolt preload, creep and moisture swelling would also relax the clamp force. This inference is not quantified by any source found here, and it conflicts with the "do not weaken the load path" goal. See section 5.

### Gaps
- I found no source that quantifies damping or stiffness for wood, cork or fibre gaskets in bolted metal joints.
- I found no exact percentage of total damping attributable to joints beyond the 10–100× ratio and the welded-versus-bolted comparison.

## 4. Precedents: machine tools, instruments, floors, sleepers, timber–steel bridges and floors, tuned mass dampers

### Takeaway
Hybrid machine-tool frames use composites, foams, sand or polymer concrete inside steel, not wood. Those hybrids show 3–30× damping gains. Steel–CLT floors are designed at about 3–5 % damping, against Eurocode 5's 1 % default. I found no wooden tuned mass damper (TMD) precedent in this pass.

### Cited Findings
- In Aggogeri et al. (2017), measured modal loss factors of machine-tool rams near 670 Hz were:
  - conventional steel ram, 0.08 %
  - Al-foam sandwich ram, 1.70 % (20–30× steel)
  - Al corrugated ram, 0.17 %
  - CFRP ram, 0.23 % at 1286 Hz
  - Source: CC BY 4.0 — [PMC5503333](https://pmc.ncbi.nlm.nih.gov/articles/PMC5503333)
- Carbon-fibre sandwiches glued to welded steel slides gave a significant increase in damping and a lower mass. A steel box beam was filled with composite to raise damping. A hybrid spindle cover had a loss factor 3–5× that of a conventional one. Source: Dunaj, Powałka, Okulik 2018 — [BazTech](https://yadda.icm.edu.pl/yadda/element/bwmeta1.element.baztech-5dcf8e81-06ad-4c10-829d-86868cf5cb97/c/dunaj_powalka_okulik_modelling_3_2018.pdf)
- Floors:
  - Steel–CLT composite floors measured 8–12 Hz, with recommended damping of 3–5 %.
  - CLT on glulam beams: 1.5–3.5 %.
  - CLT on CLT walls: about 7 %.
  - Source: Yan, PhD thesis, White Rose eTheses, free — [WhiteRose](https://etheses.whiterose.ac.uk/id/eprint/35652/1/WhiteRose_Yan.pdf)
- Eurocode 5 takes a floor modal damping ratio of 1 % unless other values are proven — [WhiteRose thesis](https://etheses.whiterose.ac.uk/id/eprint/35652/1/WhiteRose_Yan.pdf) (secondary)
- Dynamic response of steel–timber composite (STC) beams: Chiniforush, Akbarnezhad, Valipour, Dackermann, IOA. Free PDF — [IOA](https://www.ioa.org.uk/system/files/publications/AA%20CHINIFORUSH%20A%20AKBARNEZHAD%20H%20VALIPOUR%20U%20DACKERMANN%20DYNAMIC%20RESPONSE%20OF%20STEEL-TIMBER%20COMPOSITE%20STC%20BEAMS.pdf) (values not extracted)
- TMDs on CLT floors:
  - A steel multi-TMD on a CLT floor was unsatisfactory because its steel parts deformed permanently. A shape-memory-alloy TMD stayed robust, and off-tuning from changing floor mass was a noted drawback. The repository copy carries a withdrawal notice; check it before citing — [WhiteRose eprint 167755](https://eprints.whiterose.ac.uk/167755)
  - An SMA TMD on a timber–concrete floor cut peak acceleration by up to 49.91 %. *Buildings* 15(10):1642, 2025, MDPI, CC BY — [MDPI](https://www.mdpi.com/2075-5309/15/10/1642)
- Sand infill in the hollow steel sections of CLT–steel modules has been tried as passive damping, with mixed results — [Proceedings](https://www.proceedings.com/content/080/080513-0048open.pdf)

### Gaps
- I found no sourced precedent in this pass for:
  - wood-filled or wood-hybrid machine-tool frames (searches returned only composite and foam hybrids)
  - wood or cork in vehicle floors
  - railway timber sleepers or wood or cork rail pads
  - wooden TMDs or dynamic absorbers
  - musical-instrument damping numbers beyond the spruce tonewood values in section 1

## 5. Parallel versus series placement: adding damping without softening the load path

### Takeaway
Put the damper in parallel with the stiff metal path (a shunt), in regions of high modal strain energy. Keep it out of series with the path. MSE theory gives the rule: the structural loss factor is the strain-energy-weighted sum of each material's loss factor, so the damper must carry strain energy without becoming the only path.

### Cited Findings
- The MSE method traces to Ungar and Kerwin's observation on loss factors of viscoelastic systems, and it is widely used — [Torvik & Runyon, CORE](https://core.ac.uk/download/288295052.pdf)
- MSE with FE gives the plate loss factor from the strain energy stored in the damping layer for each mode — [Everstine & Marcus 1985, NTRS](https://ntrs.nasa.gov/citations/19850017578)
- Mounting hybrid damped parts into assemblies gave smaller gains than the parts showed alone. Placement relative to joints matters — [Kulisek et al.](https://yadda.icm.edu.pl/baztech/element/bwmeta1.element.baztech-ad35a070-5200-4d7d-a7a6-c9055ccae232/c/KULISEK.pdf)
- Cork particulate hybrids raised damping without a noticeable loss of stiffness, because the parallel or embedded placement does not interrupt the fibre load path — [Blacklock et al.](https://researchportal.northumbria.ac.uk/en/publications/hybrid-cork-polymer-composites-for-improved-structural-damping-pe/)

### Inferences
- The MSE relation is η_struct ≈ Σ η_i U_i / Σ U_i. This is the standard form; check it against Everstine & Marcus or Torvik before using it.
  - A wood member in parallel that carries 10 % of the modal strain energy at η = 0.01 adds about 0.001 to η. That roughly doubles a bare steel frame's material damping, but it is small compared with joints.
  - To make a large gain, wood must take a large share of the strain energy (a stiff, thick member) or work in shear between metal skins (CLD-like).
- Series placement (wood shims under clamps) lowers stiffness and preload. Parallel placement adds damping without weakening the load path:
  - bonded plywood webs and infills inside closed steel or Al sections
  - plywood shear panels bracing a frame alongside metal diagonals
  - wood-faced constraining layers

### Gaps
- I did not retrieve a sourced design guide for "shunt" or parallel damper placement in frames.

## 6. Modelling: modal analysis with structural or viscous damping, MSE, and open Python libraries

### Takeaway
Modal FE (real eigen-modes) plus MSE gives the modal loss factors. Complex-modulus harmonic analysis checks them. Rayleigh or modal viscous damping goes to time simulation and state-space models. Of the Python libraries, I verified only scikit-fem's licence (BSD-3-Clause). OpenSees is restricted to non-commercial use without a licence.

### Cited Findings
- scikit-fem 10.0.2, licence BSD-3-Clause. Verified from the installed package metadata (`pip show scikit-fem`) on this machine, 2026-12-11.
- OpenSees: copyright The Regents of the University of California. Free use is granted to educational, research and non-profit entities for noncommercial purposes. Commercial incorporation requires the UC Office of Technology Licensing. Forum posts conflict on whether project-based commercial engineering use needs a licence. **This is an NC-style restriction (flagged)** — [OpenSees licence page](https://openseesdocumentation.readthedocs.io/en/latest/developer/license.html); [forum thread](https://opensees.berkeley.edu/community/viewtopic.php?p=123785)
- MSE has been implemented in general FE codes; NASTRAN is the precedent — [NTRS 19850017578](https://ntrs.nasa.gov/citations/19850017578)

### Inferences
- MSE workflow, buildable in scikit-fem, SfePy or DOLFINx:
  1. Solve K φ = ω² M φ with real (storage) moduli.
  2. Compute U_i = ½ φᵀ K_i φ per material region.
  3. Take η_mode = Σ η_i U_i / U_total, then ζ_mode = η_mode / 2.
  4. Feed ζ into a modal state-space model; python-control handles it.
- Joint damping would enter as a separate equivalent η, or as ζ from measured or literature values, because joints dominate (section 3).

### Gaps
- I did not verify the licences of SfePy, FEniCSx/DOLFINx, PyNite, python-control or "pyvibrations" in this pass.
  - My unverified recollection: SfePy BSD-3; DOLFINx LGPL-3.0 (with Basix MIT and UFL LGPL); PyNite MIT; python-control BSD-3.
  - "pyvibrations" may not exist as a maintained package. The known alternative is vibration_toolbox (BSD).
  - Check each LICENSE file before relying on these.
- I found no Python library that implements RKU or MSE out of the box.
