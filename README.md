🏛️ University Ecosystem Semantic Digital Twin (v3.4)

A production-ready Semantic Digital Twin of a university ecosystem. This ontology moves beyond static data storage by leveraging Automated Reasoning to dynamically infer knowledge and SHACL to enforce strict data integrity.

It models complex academic scenarios including hybrid staff/student roles, transitive course prerequisites, and hidden collaboration networks.

🚀 Key Innovations

1. Automated Reasoning (OWL 2 DL)

The ontology acts as an "Inference Engine." It calculates facts that were never explicitly entered into the database.

Dynamic Student Classification: Students are automatically re-classified as FullTimeStudent or PartTimeStudent based on credit load logic (creditHours >= 12).

Collaboration Discovery: Uses Property Chains (supervises $\circ$ coAuthorsWith) to discover hidden links between professors who are connected via a shared student.

Transitive Logic: Models academic pathways (e.g., if Calc III requires Calc II, and Calc II requires Calc I, then Calc III has a transitive requirement for Calc I).

2. The "GTA Resolution" (Modeling Challenge)

The Problem: In strict OWL logic, Student and AcademicStaff are typically disjoint (mutually exclusive). A GraduateTeachingAssistant (GTA) needs to be both.
The Solution: We implemented a hybrid modeling approach reinforced by a SHACL SPARQL Constraint. This allows GTAs to hold dual roles while strictly enforcing disjointness for all other individuals to prevent logical inconsistencies.

3. Strict Technical Compliance

Type Safety: All numerical values (e.g., GPA) are explicitly typed as ^^xsd:float to ensure full compatibility with strict reasoners like HermiT.

Data Integrity: Enforces unique IDs for persons and publications without violating OWL 2 DL "Punning" restrictions.

🧪 Logic Verification (Proof of Concept)

The repository includes test data (Einstein, Heisenberg, Bohr) to prove the reasoning engine works.

Proof 1: The "Einstein Chain" (Property Chains)

Input Data:

ProfEinstein supervises GTA_Heisenberg.

GTA_Heisenberg co-authors with ProfBohr.

Inferred Result:

The reasoner calculates: ProfEinstein collaboratesThroughStudent ProfBohr.

Note: This link does not exist in the source code; it is purely inferred.

Proof 2: Dynamic Classification

Input Data:

StudentBusy has 18 credit hours.

StudentLazy has 9 credit hours.

Inferred Result:

StudentBusy $\rightarrow$ rdf:type FullTimeStudent

StudentLazy $\rightarrow$ rdf:type PartTimeStudent

🛠️ Technical Stack

Serialization: Turtle (.ttl)

Ontology Language: OWL 2 DL

Constraint Language: SHACL

Tested Reasoners: HermiT 1.4.3, Pellet

📦 How to Run (Protégé Guide)

Download: Clone this repo and open university_ontology_v3.4_final.ttl in Protégé.

Start the Brain:

Go to the Reasoner menu.

Select HermiT.

Click Start Reasoner (or Ctrl+R).

Verify Logic (Visual Method):

Navigate to the Individuals tab.

Select ProfEinstein.

Look at the "Object Property Assertions" box.

You will see inferred properties highlighted in Yellow.

Verify Logic (Query Method):

Note: Standard SPARQL tabs sometimes fail to sync with the Reasoner.

Use the DL Query tab instead.

Query: collaboratesThroughStudent value ProfBohr

Result: ProfEinstein

📂 Repository Structure

.
├── src/
│   └── university_ontology_v3.4_final.ttl  # The complete ontology source code
├── docs/
│   └── Project_Documentation.md            # Detailed technical documentation
├── images/
│   ├── inference_proof.png                 # Screenshot of reasoning results
│   └── ontology_graph.png                  # Visual graph of the class hierarchy
└── README.md                               # This file


🔮 Future Improvements

SWRL Rules: Implement Semantic Web Rule Language for complex weighted grade calculations.

API Integration: Wrap the ontology in a Python Flask/RDFLib API for web access.

Author: [Your Name]
Date: January 2026
