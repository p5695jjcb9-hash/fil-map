The Reach of Federal Indian Law, 1774–1903

An animated, interactive map of the Supreme Court’s federal Indian law decisions from Fletcher v. Peck (1810) to Lone Wolf v. Hitchcock (1903), set against the territorial growth of the United States and of its court system from the First Continental Congress (1774) onward.

Live map: https://p5695jjcb9-hash.github.io/fil-map/

What the map shows
The spread of federal courts. Historical state and territory boundaries are redrawn year by year. States (each with a federal district court), organised territories (with territorial courts that heard federal cases) and unorganised land with no court of its own are shaded differently. A panel on the map gives each category’s share of U.S. land in the lower 48 for the year shown.
Nineteen cases on one map. For each case the map marks where the dispute arose, the tribunal that heard it first (federal, territorial, state or tribal), and the route by which it reached the Supreme Court. Routes are lettered A–S in date order and appear in the year of decision.
Context. The First Continental Congress, the Northwest Territory (1787–1803), the ratification of the Constitution (1787–90), the Supreme Court’s moves from New York to Philadelphia to Washington, the Civil War and Reconstruction, and the federal courts that reached Indian Territory (Little Rock, Van Buren, Fort Smith, Muskogee).
Using the map
Play / Pause runs the timeline from 1774 to 1903; ‹ › step one year; the slider jumps to any year. Coloured marks above the slider jump to each decision. Shaded bands mark the Revolution, ratification and the Civil War.
Zoom with the + / − buttons or the scroll wheel, and drag to move around. Preset views cover Georgia and Illinois, Indian Territory and the Plains, and the Far West.
Click any numbered marker for the place, what happened there, coordinates and how precisely it is located. Click a lettered route, or a case in the key or the case list, for the holding and procedural route.
Filter by doctrinal group using the buttons above the map.
Cases
	Case	Decided	First tribunal
A	Fletcher v. Peck, 10 U.S. (6 Cranch) 87	1810	U.S. Circuit Court, D. Mass. (Boston)
B	Johnson v. M’Intosh, 21 U.S. (8 Wheat.) 543	1823	U.S. District Court, D. Ill. (Vandalia)
C	Cherokee Nation v. Georgia, 30 U.S. (5 Pet.) 1	1831	Original jurisdiction (Supreme Court)
D	Worcester v. Georgia, 31 U.S. (6 Pet.) 515	1832	Gwinnett County Superior Court, Ga. (Lawrenceville)
E	Mitchel v. United States, 34 U.S. (9 Pet.) 711	1835	Superior Court of Middle Florida (Tallahassee)
F	United States v. Rogers, 45 U.S. (4 How.) 567	1846	U.S. Circuit Court, D. Ark. (Little Rock)
G	United States v. Holliday, 70 U.S. (3 Wall.) 407	1866	U.S. Circuit Court, E.D. Mich. (Detroit)
H	The Kansas Indians, 72 U.S. (5 Wall.) 737	1867	Johnson and Miami county courts; Supreme Court of Kansas
I	The New York Indians, 72 U.S. (5 Wall.) 761	1867	New York courts; Court of Appeals (Albany)
J	United States v. Cook, 86 U.S. (19 Wall.) 591	1874	U.S. Circuit Court, E.D. Wis.
K	United States v. McBratney, 104 U.S. 621	1882	U.S. Circuit Court, D. Colo. (Denver)
L	Ex parte Crow Dog, 109 U.S. 556	1883	First Judicial District Court, Dakota Territory (Deadwood)
M	Elk v. Wilkins, 112 U.S. 94	1884	U.S. Circuit Court, D. Neb. (Omaha)
N	United States v. Kagama, 118 U.S. 375	1886	U.S. Circuit Court, D. Cal. (San Francisco)
O	Choctaw Nation v. United States, 119 U.S. 1	1886	Court of Claims (Washington)
P	Talton v. Mayes, 163 U.S. 376	1896	Cherokee Nation courts (Tahlequah); U.S. court, W.D. Ark. (Fort Smith)
Q	Ward v. Race Horse, 163 U.S. 504	1896	Uinta County, Wyo.; U.S. Circuit Court, D. Wyo. (Cheyenne)
R	Stephens v. Cherokee Nation, 174 U.S. 445	1899	U.S. Court in the Indian Territory
S	Lone Wolf v. Hitchcock, 187 U.S. 553	1903	Supreme Court of the District of Columbia

The map uses the year each case was decided, which for several cases differs from the term year in the citation (Holliday, the Kansas and New York tax cases, Cook and McBratney).

Method and caveats
Statehood stands in for a federal district court. Congress usually created a district court at or near admission, but not always on the same day. Unorganised land had no court of its own unless Congress attached it to a neighbouring court; Indian Territory is labelled with the court that reached it in each period.
Boundaries before 1783. The boundary data begin with the Treaty of Paris (3 September 1783). For 1774–82 the thirteen states are shown within their 1783 lines.
Cherokee lands in Georgia appear as part of Georgia before removal, because the boundary data draw states as the states claimed them.
Precision varies. Each place is marked as a building, town, county or general area. Some places are approximate or notional: the McBratney killing is recorded only as “within the Ute Reservation”, and the Rogers killing only as within the Cherokee Nation. Colonial Kaskaskia was destroyed by the Mississippi in 1881.
Conflicting sources are noted on the map, for example on whether the Arkansas federal court first reached Indian country in 1837 or 1844.
Modern base layers. The underlying land outline and rivers are modern.
Data sources
Historical state and territory boundaries: Atlas of Historical County Boundaries, © Newberry Library, licensed CC BY-NC-SA, accessed through the rOpenSci USAboundariesData package.
Base map: U.S. Census Bureau boundaries via the us-atlas package; rivers from Natural Earth (public domain).
Case facts: United States Reports; Federal Cases; Federal Judicial Center court histories; National Archives finding aids (Record Group 21); Encyclopedia of Oklahoma History and Culture; Cherokee Phoenix; Sheila Simon, Johnson v. M’Intosh: 200 Years of Racism that Runs with the Land, S. ILL. U. L.J. (2023).
Files
File	Contents
index.html	The map page: layout, case and place data, and all code
base.json	Modern land outline and rivers, projected (Albers equal-area)
hist.json	Dated historical state and territory boundaries, 1783–1903, with yearly land-share figures

The page loads its two data files by relative path, so keep all three files together. Because browsers block those loads from a file opened directly on your own computer, run a local web server to view it offline:

python3 -m http.server

then open http://localhost:8000.

Embedding

To embed the map in another site (for example a WordPress Custom HTML block):

html
<iframe src="https://YOUR-USERNAME.github.io/fil-map/"
        title="The Reach of Federal Indian Law, 1774–1903"
        style="width:100%;height:900px;border:0"
        loading="lazy"></iframe>
Licence

The historical boundary data in hist.json derive from the Newberry Library’s Atlas of Historical County Boundaries and are shared under the same licence, CC BY-NC-SA. Any reuse must credit the Newberry Library, be non-commercial, and be shared on the same terms.
