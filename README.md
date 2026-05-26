# Use and extend the .skills folder

The `.skills` directory contains the skills and their associated documentation for the `diataxis-skills` project. This README provides instructions on how to use and extend the skills folder, detailing the structure and purpose of the contents within the `.skills` directory.

## Directory Structure

```
.skills/
├── README.md                        ← how to use and extend the skills folder
└── skill-name/
    ├── README.md                    ← skill documentation
    ├── SKILL.md                     ← workflow instructions
    └── references/
        ├── supporting-files.md            ← specific cases, templates   
```

## Purpose

The `.skills` directory is designed to house various skills that can be utilized for classifying documentation pages according to the Diátaxis framework. Each skill has its own subdirectory containing documentation, workflow instructions, and reference materials.

## Extending the Skills

To extend the skills folder:

1. **Create a New Skill**: Add a new directory under `.skills/` for your skill.
2. **Documentation**: Include a `README.md` file to document the skill's purpose and usage.
3. **Workflow Instructions**: Create a `SKILL.md` file to outline how to implement the skill.
4. **References**: Add a `references/` directory with relevant documents such as type definitions and conceptual reasoning.

## Usage

To use the skills, refer to the specific skill's README and follow the instructions provided in the `SKILL.md` file. Ensure that you understand the structure and purpose of each file to effectively implement and extend the skills as needed.