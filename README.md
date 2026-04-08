📦 B-ENGINE Stimulus Repository
🔷 Overview

This repository contains the Stimulus Database of the B-ENGINE system.
Stimuli represent real-world sources (people, places, objects, industries, etc.) that act as the foundational inputs for prompt formulation and innovation workflows.

Each stimulus is structured into:

Variables
Metrics
Framework mappings
Supporting media

This enables systematic mashup, traceability, and high-quality prompt generation for medical device and healthcare innovation.

🔷 Purpose
To build a structured input space for B-ENGINE
To convert real-world observations into usable prompt components
To enable cross-domain combinations (mashups)
To support Identify → Innovate → Implement workflows
🔷 Stimulus Categories

The repository organizes stimuli into the following core categories:

🦀 Animals – Biological inspiration, movement, adaptation
🏔️ Places – Environments, infrastructure, context of use
🔧 Objects – Tools, devices, physical artifacts
👤 People – Personas, users, stakeholders
📖 Books – Knowledge sources, theories, documented insights
🏭 Industries – Domains like healthcare, aviation, music, film

These categories are expandable and will evolve over time.

🔷 Structure of Each Stimulus

Each stimulus folder typically contains:

stimulus_name/
├── 00_README.md
├── description.md
├── variables/
├── metrics/
├── frameworks/
├── media/
└── metadata.yaml
Key Components
Description → What the stimulus is
Variables → Extracted features (qualitative/quantitative)
Metrics → Measurable parameters
Frameworks → Applicable design/analysis frameworks
Media → Images, videos, references
Metadata → Tags, category, relationships
🔷 Role in Prompt Formulation

Stimuli act as building blocks of prompts.

🔹 Basic Prompt Flow
Stimulus → Variables → Metrics → Framework → Prompt → Output
🔹 Example
Stimulus: Stethoscope
Variables: Sensitivity, portability, frequency range
Metrics: Hz range, weight, accuracy
Framework: DFV mapping

➡️ Used to construct structured prompts for:

Device design
Signal processing
Clinical applications
🔷 Mashup Logic

Multiple stimuli can be combined to generate new insights:

Stimulus A + Stimulus B + Framework → Novel Prompt → Innovation Output
Example Mashup
👤 Patient behavior
🔧 Wearable device
🏭 Healthcare industry

➡️ Output:

Remote monitoring device concept
AI-based alert system
🔷 How to Use This Repository
Explore relevant stimulus categories
Extract variables and metrics
Select appropriate frameworks
Combine multiple stimuli (mashup)
Formulate structured prompts
Generate outputs using AI models
🔷 Contribution & Expansion

This repository is continuously evolving.

Future additions may include:

New stimulus categories
Standardized variable libraries
Cross-stimulus relationships
SCALE mappings (device categories)
🔷 Alignment with B-ENGINE

This repository represents the Stimulus Layer of B-ENGINE:

Inputs → Stimuli
Processing → Mashup + Frameworks
Outputs → Device concepts, insights, models
Scale → Target medical device/category
🔷 One-Line Summary

From real-world stimuli to structured prompts—powering systematic medical innovation.
