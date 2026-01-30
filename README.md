# 🏛️ University Ecosystem Semantic Digital Twin

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![OWL 2 DL](https://img.shields.io/badge/OWL-2%20DL-blue.svg)](https://www.w3.org/TR/owl2-overview/)
[![SHACL](https://img.shields.io/badge/SHACL-Validation-green.svg)](https://www.w3.org/TR/shacl/)

A production-ready Semantic Digital Twin of a university ecosystem, leveraging **Automated Reasoning** and **SHACL validation** for intelligent knowledge inference and data integrity.

## 🎯 Overview

This project implements a **Semantic Digital Twin** of a comprehensive university environment, modeling complex multi-layered relationships among Staff, Students, Infrastructure, and Research entities. Unlike traditional databases, this ontology uses **OWL 2 DL Reasoning** to dynamically infer new knowledge and **SHACL** to enforce strict data quality rules.

## ✨ Key Features

### 1. 🧠 Automated Reasoning (Inference Engine)
- **Dynamic Classification**: Automatically classifies students as `FullTimeStudent` or `PartTimeStudent` based on credit hours (≥12 credits)
- **Collaboration Discovery**: Infers hidden research networks using property chains (`supervises ◦ coAuthorsWith`)
- **Transitive Pathways**: Models academic prerequisites through transitive properties
- **Role Inference**: Automatically determines academic roles and relationships

### 2. 🎓 The "GTA Resolution"
- **Problem**: In strict logic, `Student` and `AcademicStaff` are disjoint (mutually exclusive)
- **Solution**: Hybrid modeling approach with SHACL SPARQL Constraint allowing `GraduateTeachingAssistant` instances to hold dual roles
- **Validation**: Strict enforcement preventing role conflicts for all other individuals

### 3. 🔒 Data Integrity & Validation
- **Type Safety**: Explicit `xsd:float` typing for numerical values
- **Unique IDs**: SHACL-enforced unique identifiers preventing logical punning errors
- **Constraint Validation**: Comprehensive SHACL shapes for business rule enforcement
- **Consistency Checking**: Automated logical consistency verification
