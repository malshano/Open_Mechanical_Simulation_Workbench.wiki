<!-- Made from README.md by benchmarks/ui/make_wiki.py. Do not edit here: edit the file in the repository. -->

# Validation

Each study type has a test against a published result. A script operated the application with real mouse clicks and typed values. It did not call the solver directly.

Error = (result − reference) / reference. A positive error means the result is too high.

| Study | Test | Result | Reference | Error |
|---|---|---|---|---|
| Static structural | Cantilever beam, tip deflection | 1.5224 mm | 1.5268 mm, Timoshenko beam theory | −0.28 % |
| | Cantilever beam, bending stress | 90.31 MPa | 90.33 MPa, beam theory | −0.03 % |
| | Plate with a hole, stress concentration factor | 2.528 | 2.5065, Peterson / Roark | +0.9 % |
| Vibration | Clamped bar, first bending mode | 104.6 Hz | 104.4 Hz, Blevins | +0.15 % |
| Heat conduction | Fin, heat flow | 5.55 W | 5.551 W, Incropera | −0.02 % |
| | Wall that cools, temperature | largest difference 0.075 K | Heisler series, Incropera | 0.04 % of 180 K |
| Topology optimisation | Half MBB beam 150 × 50, compliance | 191.25 | 191.49, [Andreassen et al. 2011](https://doi.org/10.1007/s00158-010-0594-7) | −0.13 %, [see note](#notes) |
| Electronics cooling | Heated cavity, Nusselt number, Ra 10³ | 1.122 to 1.134 | 1.118, [de Vahl Davis 1983](https://doi.org/10.1002/fld.1650030305) | +0.4 to +1.4 % |
| | Ra 10⁴ | 2.146 to 2.246 | 2.243 | −4.3 to +0.1 % |
| | Ra 10⁵ | 4.852 to 4.909 | 4.519 | **+7.4 to +8.6 %** |
| External aerodynamics | Flat plate, friction coefficient | 0.002930 and 0.003078 | 0.002985, Blasius / Schlichting | −1.9 % and +3.1 % |
| | Cylinder, drag coefficient, Re 40 | 1.622 to 1.638 | 1.522, [Dennis and Chang 1970](https://doi.org/10.1017/S0022112070001428) | **+6.5 to +7.6 %** |
| | | | 1.498, [Fornberg 1980](https://doi.org/10.1017/S0022112080000419) | **+8.3 to +9.3 %** |
| Flutter | Coming soon | | | |

## Notes

- Three results are not good. They are the cavity at Ra 10⁵, the cylinder drag, and the topology result. The cause is not known.
- Topology: the paper uses a point load. The application uses a small face. With the same load, the error is about +5 %.
- The Dennis and Chang values are less accurate than the Fornberg values. Fornberg gives the better reference.
- Some reference values were checked against the original paper. Some were checked only against other papers. [REFERENCES.md](References) shows which.
- Full results, limits, and grades: [validation report](Validation).
- Each test is an example in the application. Open the start page and select **Literature benchmarks**.

<table>
<tr>
<td width="33%"><img src="https://raw.githubusercontent.com/malshano/Open_Mechanical_Simulation_Workbench/staging/docs/benchmarks/img/example_cantilever_slender_3_mesh.jpg" alt="Mesh of the cantilever beam"><br>Beam mesh: 19,705 cells.</td>
<td width="33%"><img src="https://raw.githubusercontent.com/malshano/Open_Mechanical_Simulation_Workbench/staging/docs/benchmarks/img/example_cantilever_slender_4_result_card.jpg" alt="Beam stress and the comparison with the published value"><br>Beam stress. The card shows the result and the published value.</td>
<td width="33%"><img src="https://raw.githubusercontent.com/malshano/Open_Mechanical_Simulation_Workbench/staging/docs/benchmarks/img/modal_cantilever_bar_5_mode1.jpg" alt="First bending mode of the bar"><br>Bar, first bending mode.</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/malshano/Open_Mechanical_Simulation_Workbench/staging/docs/benchmarks/img/heat_fin_adiabatic_medium_4_results.jpg" alt="Temperature in a fin"><br>Fin temperature.</td>
<td><img src="https://raw.githubusercontent.com/malshano/Open_Mechanical_Simulation_Workbench/staging/docs/benchmarks/img/topopt_mbb_150x50_r4p5_6_shape.jpg" alt="Optimised shape of the MBB beam"><br>Topology optimisation: MBB beam shape.</td>
<td><img src="https://raw.githubusercontent.com/malshano/Open_Mechanical_Simulation_Workbench/staging/docs/benchmarks/img/cht_cavity_Ra1e4_1.5mm_3_mesh.jpg" alt="Mesh of the heated cavity"><br>Heated cavity mesh: 67,388 cells.</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/malshano/Open_Mechanical_Simulation_Workbench/staging/docs/benchmarks/img/cht_cavity_Ra1e4_1.5mm_5_results.jpg" alt="Air speed in the heated cavity"><br>Air speed in the cavity, Ra 10⁴.</td>
<td><img src="https://raw.githubusercontent.com/malshano/Open_Mechanical_Simulation_Workbench/staging/docs/benchmarks/img/aero_plate_coarse_4c_layers.jpg" alt="Wall layers on the flat plate"><br>Flat plate: wall layers.</td>
<td><img src="https://raw.githubusercontent.com/malshano/Open_Mechanical_Simulation_Workbench/staging/docs/benchmarks/img/aero_cylinder_re40_medium_4_mesh_cut_size.jpg" alt="Cut through the cylinder mesh"><br>Cylinder mesh: cell size near the body.</td>
</tr>
</table>

## Reports

Each report has the setup steps, the result tables, every picture with a caption, and the limits.

- [Static structural](https://github.com/malshano/Open_Mechanical_Simulation_Workbench/blob/staging/docs/benchmarks/static_structural.md)
- [Vibration](https://github.com/malshano/Open_Mechanical_Simulation_Workbench/blob/staging/docs/benchmarks/vibration_modal.md)
- [Heat conduction](https://github.com/malshano/Open_Mechanical_Simulation_Workbench/blob/staging/docs/benchmarks/heat_conduction.md)
- [Topology optimisation](https://github.com/malshano/Open_Mechanical_Simulation_Workbench/blob/staging/docs/benchmarks/topology_optimization.md)
- [Electronics cooling (heated cavity)](https://github.com/malshano/Open_Mechanical_Simulation_Workbench/blob/staging/docs/benchmarks/cht_enclosure.md)
- [External aerodynamics](https://github.com/malshano/Open_Mechanical_Simulation_Workbench/blob/staging/docs/benchmarks/external_aero.md)
- [Sources and their verification status](References)
- [Result files](https://github.com/malshano/Open_Mechanical_Simulation_Workbench/tree/staging/benchmarks/results) and [action logs](https://github.com/malshano/Open_Mechanical_Simulation_Workbench/tree/staging/docs/benchmarks/transcripts)
- [Overview page as HTML](https://github.com/malshano/Open_Mechanical_Simulation_Workbench/blob/staging/docs/benchmarks/index.html) (open the file and select **Raw** to download it)
