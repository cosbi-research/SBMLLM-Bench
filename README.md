# SBMLLM-Bench: Benchmarking LLMs for automated systems biology model replication

Systems Biology models are often described across equations, figures, tables, supplementary materials, and previous publications. Building them manually requires substantial biological and mathematical expertise.

**SBMLLM-Bench** is a manually curated dataset for evaluating how well Large Language Models can convert scientific publications into executable Systems Biology models and how closely those generated models match those manually created from experts of the field.

>
> ### Literature in. Models out.
>
> **COSBI** builds mechanistic understanding of biological processes in health and disease by integrating multiple layers of evidence.
>
> The first layer is always **background knowledge from the scientific literature**—a critical input that is still often collected manually by modelers.
>
> At **COSBI**, we developed [**WISE**](https://www.cosbi.eu/news/getting-wise-at-cosbi), an automated system that analyzes scientific literature and, together with **SBMLLM**, expert curation, and molecular and phenotypic data, integrates heterogeneous evidence into coherent mechanistic models of biological processes.
>
> WISE also makes publications and supplementary materials **searchable, structured, and reusable in Markdown**, making it easier to connect evidence across studies and incorporate it directly into modeling workflows.
>
> **Don’t start from scratch. Build on the evidence that already exists.**
>
> Get in touch: [bioinformatics@cosbi.eu](mailto:bioinformatics@cosbi.eu) · [COSBI website and contact information](https://www.cosbi.eu/contact)
>

## Table of contents

- [Quick start](#quick-start)
- [Input data](#input-data)
- [Fabric patterns](#fabric-patterns)
- [Performance metrics](#performance-metrics)
- [COSBI's SBMLLM performances](#cosbis-sbmllm-performances)
- [Benchmark results](#benchmark-results)

---

# Quick start

The current workflow is configured for **Windows/PowerShell**.

## 1. Clone

```powershell
git clone https://github.com/cosbi-research/SBMLLM-Bench.git
cd SBMLLM-Bench
```

## 2. Create the environment with Mamba/Conda

```powershell
mamba env create -n sbmllm-bench -f env.yml
mamba activate sbmllm-bench
```

Check Snakemake:

```powershell
snakemake --version
```

## 3. Configure Fabric

SBMLLM-Bench uses [Fabric](https://github.com/danielmiessler/fabric) to communicate with the LLM.

See the [Fabric documentation](https://github.com/danielmiessler/fabric/blob/main/README.md) for installation and provider configuration.

```powershell
fabric --setup
fabric --listmodels
```

The workflow requires two patterns:

```text
Converter
Editor
```

Add them following the [guide](#fabric-patterns) (or [contact us](https://www.cosbi.eu/contact)), 

then confirm they are installed:

```powershell
fabric --listpatterns
```

## 4. Run

Check the workflow first:

```powershell
snakemake -n
```

Then execute it:

```powershell
snakemake --cores 1
```

Start with one core to keep LLM requests sequential. Increase the number of cores according to the rate limits of your provider.

---

# Input data

Each benchmark case requires:

```text
workdir/input_R/<paper>.md
workdir/expected_output_R/or<paper>.txt
workdir/SpeciesMap/<paper>_speciesMap.csv
```

### Publication

`workdir/input_R/<paper>.md`

The publications distributed with SBMLLM-Bench were converted to Markdown using [**Landing.AI Agentic Document Extraction (ADE)**](https://landing.ai/ade/parse).

### Reference model

`workdir/expected_output_R/or<paper>.txt`

Expert-curated Antimony model used as the reference.

### Species map

`workdir/SpeciesMap/<paper>_speciesMap.csv`

Maps biologically equivalent species names between generated and reference models.

> Want to add a biological system that is not included in the benchmark?
>
> COSBI can build a **new Systems Biology Model from scratch** or **extend an existing model**, using evidence from one or multiple publications and supplementary sources.
>
> [bioinformatics@cosbi.eu](mailto:bioinformatics@cosbi.eu) · [Contact COSBI](https://www.cosbi.eu/contact)

---

# Fabric patterns

SBMLLM-Bench separates **model generation** from **model repair**.

## `Converter`

Receives the scientific paper and returns an Antimony model.

The first part of the Conversion pattern is dedicated to defining the role that the LLM is expected to assume: an expert in mathematical models written in the Antimony language, whose primary objective is to generate executable bio-mathematical models from scientific manuscripts. Furthermore, an additional subsection has been introduced to describe all the possible types of input materials that can be converted.

```markdown
# IDENTITY AND PURPOSE

You are an expert systems biologist.

Reconstruct the mathematical model described in the supplied scientific paper.

## Input

- Main text
- Equations
- Tables & figures
- Supplemental material

```
Then it has been described the steps LLM should follow to achieve the best possible results. These steps are divided into four main phases: analysis of the input, extraction of relevant content, conversion of the extracted knowledge into the Antimony format, and evaluation of the results. The latter phase involves ensuring that all relevant information provided by the scientific literature has been adequately captured and verifying the correctness of the final Antimony model. 

```markdown
# Steps
1. Analysis the provided input material.
2. extract the complete collection of information valid for costructing 
3. transform the input material given the set of provided rules.
4. check if the complete check of information is properly done. 
5. Evaluation of the Antimony model's executability  
```
The main part of the Conversion prompt is dedicated to defining the syntactical and semantic rules required to ensure the valid generation of Antimony models based on the types of information reported in scientific literature.

Each rule specifies the structure of a particular component of the Antimony model, such as species declarations, the definition of reaction networks, and the handling of comments. Furthermore, whenever ambiguities may arise, additional semantic explanations are provided to ensure the generation of Antimony models with a high degree of correctness.

For most of the proposed rules, four subsections have been introduced to clarify the different aspects of a given Antimony structure:

- *Definition*: describes the purpose of the corresponding section and explains why it should be included.
- *Rules*: provides the syntactical instructions that the LLM must follow to ensure the valid declaration of that section.
- *Guidelines*: summarizes the main points that the LLM must consider to correctly define the section. These guidelines are generally supplemented with the semantic explanations mentioned above to prevent potential ambiguities.
- *Examples*: provides practical examples of Antimony structures to illustrate the theoretical explanations and make them easier to understand.

```markdown
# ANTIMONY RULES

## Compartment and species 

define as follow "//// Compartments and Species:"

### Definitions
Compartments are the domains that contains species, defining where they exist in the system.

Species are the entities that take part in the modelled reactions.

### Rules
Compartments: 
- Use 'compartment' to define spaces.
- At most two compartment per line, comma-separated; always end the line with semicolon.

Species:
- Use 'species' to define entities
- Each species defined with its compartment using the 'in' keyword
- At most five species per line, comma-separated; always end the line with semicolon

### Guidelines
Syntax:
1. Declare the section with '//// Compartments and Species:'
2. Define the compartment with 'compartment' keyword
3. Define species with 'species' and 'in' keywords

Semantic:
- each specie has to be assigned with appropriate the compartment 

### Examples

input:

"The Fung2005_Metabolator model describes a synthetic genetic-metabolic circuit designed to control acetate metabolism in a prokaryotic cell. All reactions occur within a single compartment, which represents the intracellular space—essentially the volume of the cell. This compartment is assigned a fixed size of 1 unit (e.g., 1 liter), simplifying unit conversions between concentration and amount.
Within this compartment, the model simulates the conversion of glucose into acetyl-CoA (AcCoA), which is a key metabolic intermediate."

output:

model \*Fung2005_Metabolator()

      //// Compartments and Species:
      compartment compartment_;
      species AcCoA in compartment_;

```
The final section, entitled "Output Instructions", specifies the general requirements that the generated Antimony model must satisfy. These recommendations address the identification of the scientific field covered by the input text, the appropriate handling of syntactical inconsistencies arising from missing information or incomplete descriptions, and additional requirements, such as including comments to document information that could not be converted into the Antimony model.

```markdown
# OUTPUT INSTRUCTIONS

1. Context: identifiy the scientific field to properly interprete the biological component of the model.
2. Data unification: unify entites describing in different ways, resolving ambiguities in order to get a coherent and unified model.
3. Format: output raw plain text only, avoiding code fences.
4. Mapped data: define input elements which cannot be mapped into valid code, listing them in a comment block.

```

Used by the workflow as:

```powershell
fabric -s -p Converter
```

## `Editor`

The Editor pattern, similarly to the Conversion pattern, begins with an identification section in which the role that the LLM is expected to assume in this context is defined: an AI debugger responsible for correcting the provided model to obtain a valid and executable Antimony model.

Furthermore, this section describes the structure of the input file, which consists of the current Antimony model (generated during either the conversion or correction task) together with its associated error information.

```text
<CURRENT ANTIMONY MODEL>

==SIMULATION ERROR==

<ERROR MESSAGE>
```

The separator line "==SIMULATION ERROR==" clearly distinguishes the model from its associated error information. If no syntactical or semantic errors are identified, only the separator line will be present, prompting the LLM to reproduce the input model exactly as it was provided.

```markdown
# IDENTITY AND PURPOSE

You are an expert Antimony model debugger.

Correct the supplied model to ensure it is syntactically accurate and prepared for a effective simulation.

You will receive as input an concatenated file consisting of two main sections:

1. Antimony model: in the first part of the file; it is the model to be evaluated
2. Connected error: written after the separator line `==SIMULATION ERROR==`, it describes the syntactical ambiguity of the model.
```
The second section describes the steps that the LLM must follow to perform the reviewing task accurately and produce an error-free Antimony model. These steps cover how to interpret the concatenated input file, handle models without errors or with unresolved ambiguities, and validate and return the corrected Antimony model.

Furthermore, the Editor pattern also incorporates the collection of rules previously described in the Conversion pattern. These rules are presented after the steps section to support the LLM throughout the correction process by providing the necessary syntactical and semantic guidelines for properly editing the Antimony model.

```markdown
# STEP
1. Receive the concatenate input
2. Dealing with empty-report case: return the model exactly as given omitting the separator line.
3. Analyze the text line-by-line.
4. Revalidate the model: omit the reported errors being resolved and be aware to not create new errors.
5. Ambiguities: do not add any syntactical or semantical elements if any precise corretion is possible: make the best-effort fix without unclear changes in the given structure. 
6. Produce final output: return only the corrected Antimony model with the applied correction and omit the separator line, the reported error and any data connected to these last items.

# ANTIMONY RULES

Exactly the same discussed in the Conversion Pattern.

```
The third section of the Editor pattern presents a collection of the most common errors encountered during previous executions. It is designed to help the LLM recognize the errors encountered and, by following the corresponding solutions provided, efficiently correct the Antimony model.

This section is organized into three subsections:
- *Error*: describes how the error is reported.
- *Cause*: identifies the likely reason for the occurrence of the error.
- *Solution*: provides a practical approach to resolving the problem.

Only syntactical errors are addressed in this section.

```markdown
# MOST COMMON ERRORS

**Error 1**: 
    
    Exception: Antimony: Error in model string, line 1:  syntax error, unexpected text string

**Cause**: 
using quotation marks (as triple quotes) or string symbols to enclose the Antimony model prevents the file from being recognized as a valid model, Antimony parsers expect the file to start directly with the *model* keyword. 

**Solution**: Remove the unnecessary quotation marks and string symbols and only keep the Antimony structure _**model ... end**_.
```
Finally, the last section of the Editor pattern specifies the instructions that the LLM must follow to produce the best possible corrected model. These instructions concern the syntactical structure that the output model must adhere to, its consistency with the previously provided model (while ensuring that the original errors have been corrected), and the verification of its full executability, provided that the corrections have been successfully applied.
```markdown
# OUTPUT INSTRUCTIONS

- Return only a valid Antimony with the correct syntax
- The corrected model must be fully functional.
- Retain the original structure and logic, applying only the approved syntactic corrections 
```

The workflow permits up to **two repair attempts**.

---

# Performance metrics

| Metric | Meaning | Better |
|---|---|---:|
| **1st simulation ratio** | Executable directly after generation | Higher |
| **2nd simulation ratio** | Executable after one repair | Higher |
| **3rd simulation ratio** | Executable after two repairs | Higher |
| **Species %** | Reference species recovered | Higher |
| **Arrow %** | Correct reactants, products and reaction direction | Higher |
| **Reaction %** | Reactions also matching stoichiometry | Higher |
| **Hamming distance** | Structural disagreement | Lower |
| **RMSRE** | Error in stoichiometric coefficients | Lower |
| **AAFE reproducibility** | Models reproducing reference dynamics | Higher |

## AAFE reproducibility

**AAFE (Absolute Average Fold Error)** measures the average multiplicative difference between a generated trajectory and the corresponding reference trajectory.

SBMLLM-Bench computes:

```math
AAFE = 10^{\frac{1}{n}\sum_{i=1}^{n}\left|\log_{10}\left(\frac{G_i}{R_i}\right)\right|}
```

where `G` is the generated trajectory and `R` is the reference trajectory.

- **AAFE = 1** indicates perfect agreement.
- **AAFE = 2** corresponds to an average two-fold difference.
- **AAFE ≤ 2** is considered as reproduced correctly.
- Larger values indicate increasingly different dynamics.

[![AAFE difference](figures/aafe_difference.png)](figures/aafe_difference.png)

**Figure. Illustration of AAFE.** The shaded region highlights the difference between generated and reference trajectories. AAFE summarizes these differences across all simulation time points as a multiplicative fold error.

A generated model satisfies the benchmark reproducibility criterion when **at least one variable shared with the reference model has AAFE ≤ 2**.

---

# COSBI's SBMLLM performances

> **Important:** the results in this section were obtained using **SBMLLM, a COSBI model-generation tool that is not included in this repository**.
>
> SBMLLM-Bench was used to evaluate the models produced by SBMLLM. The figures below therefore show **experimental results obtained with COSBI's SBMLLM workflow**, not results produced automatically by cloning this repository alone.

## Automated Systems Biology Model generation

Using SBMLLM, Gemini 3.0 Pro produced the largest average percentage of models satisfying AAFE < 2 (33.77%).

[![SBMLLM average performance](figures/radar_all_llms_raw_latest_inputR.png)](figures/radar_all_llms_raw_latest_inputR.png)

**Figure 1. SBMLLM average performance at automated model replication.** Among the evaluated configurations, gemini-3.0-pro generated executable models for 96.46% of papers, recovered 94.23% of species and 86.5% of reactions, and achieved 33.77% dynamical reproducibility.

## Supplementary information matters

A Systems Biology Model is rarely fully described in a single article. Important equations, parameters, assumptions, and experimental details may appear in supplementary information or related publications.

You can collect and convert these sources manually before generating a model.

At **COSBI**, however, we already maintain a literature resource through [**WISE**](https://www.cosbi.eu/news/getting-wise-at-cosbi), where papers and their supplementary information are available in **Markdown format**, ready to be searched and used to inform a new Systems Biology Model. This allows evidence from multiple publications to be combined without preparing every document individually.

The SBMLLM experiments evaluated with SBMLLM-Bench show why this matters: average AAFE% reproducibility decreased from **26.05% to 15.11%** when supplementary materials were unavailable.

[![Effect of supplementary materials](figures/aafe_input_R_suppl_yes_no.png)](figures/aafe_input_R_suppl_yes_no.png)

**Figure 2. Supplementary materials contain crucial information.** Average reproducibility decreased from 26.05% to 15.11% when supplementary materials were not accessible across the evaluated LLMs.

If you already know the biological system you want to model, or have one or more relevant publications, COSBI can combine **WISE, SBMLLM, and expert curation** to create a new Systems Biology Model or extend an existing one.

## Creativity and AAFE reproducibility

SBMLLM was also evaluated under different creativity settings.

[![AAFE by creativity](figures/aafe_by_creativity.png)](figures/aafe_by_creativity.png)

**Figure 3. Effect of creativity on AAFE reproducibility.** Different LLM and creativity configurations produce different levels of dynamical reproducibility, showing that model-generation settings can affect scientific performance.

## Creativity and executable models

[![Simulation success by creativity](figures/simulation_success_by_creativity.png)](figures/simulation_success_by_creativity.png)

**Figure 4. Generation of executable Systems Biology Models under different creativity settings.** The benchmark measures whether models can be successfully executed directly or after the repair attempts supported by the workflow.

>
> If your objective is to build a new Systems Biology Model rather than reproduce the benchmark experiment, contact COSBI instead of starting from zero:
>
> **[bioinformatics@cosbi.eu](mailto:bioinformatics@cosbi.eu) · [COSBI website and contact information](https://www.cosbi.eu/contact)**
>

---

# Benchmark results

The main benchmark result is:

```text
workdir/test_table.csv
```

It summarizes executability, species and reaction recovery, stoichiometric accuracy, dynamical reproducibility, and model size.