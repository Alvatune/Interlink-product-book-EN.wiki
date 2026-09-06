# Revisions, product structure and configuration

## Why the latest revision is not always the right one

The designer of a prototype machine, a serial-production order planner and a service engineer may open the same drive and legitimately obtain different results. The designer is examining working changes, the planner uses a solution authorized for production, and the service engineer needs to see what was handed over for a particular physical instance several years ago.

An Interlink structure position may point to an object without permanently fixing one of its revisions. The revision is determined for a particular task. The system explicitly distinguishes the engineering revision, its content and the selection basis: this supports both convenient development and accurate history.

**Chapter status:** an accepted target model aligned with the architecture as of 6 September 2026. Complete execution and user interfaces still need to be implemented and verified.

## Object, engineering revision, published state and working copy

An object might be “RC-250 gearbox housing”, independently of its changes. An engineering revision is “housing revision B”: it has its own designation, origin and lifecycle. A published state is the exact content of that revision after a particular completion of work. A working copy contains editable revision materials that an engineer is still preparing.

Suppose a manufacturing engineer discovers an incorrect hole depth in housing revision B. If the process permits editing this revision, the correction may result in a new published state of **the same revision B**. The old content is not overwritten. If the change requires a new engineering revision, it is created through a separate deliberate action: revision C, for example.

```mermaid
flowchart TD
    A["Gearbox housing"] --> B["Engineering revision B"]
    B --> C["Published content before the correction"]
    B --> D["Working copy with the correction"]
    D -->|"Separate publication"| E["New published content of B"]
```

New content does not necessarily mean a new engineering revision number. An ordinary working-copy save is not publication. Permission to correct a revision depends on its process and the actor's authority, not merely on the existence of a working copy.

## Three different decisions about precision

| Decision | What it preserves | What may change on the next read |
|---|---|---|
| Select a revision of the object | The object itself and the declared selection inputs | The selected engineering revision and its content |
| Pin an engineering revision | For example, always use revision B | The permitted content of B: published or working, according to the mode |
| Specify an exact published state | Particular immutable content of B | The selected content does not change |

A revision pin prohibits switching to another engineering revision, but does not mean that its content will never change. An official signature or production handover requires a more precise reference: a published state. An exploratory calculation may also use an immutable saved copy of working materials: that is an exact basis for analysis, but is not yet publication of the revision. See [[revision pins and exact content|Selection-exact-fixation]] and [[iterations|Selection-iterations]].

A [[persistent revision preference|Selection-soft-concretion]] also retains a preferred revision **at a particular position**. It survives completion of the work, but may be overridden by a higher-priority source or temporarily disabled by the lifecycle. It is not a one-time package setting.

## Where work is prepared and where selection is defined

A workspace holds unfinished materials. A selection context holds agreed revision assignments, including revisions that no one is currently editing. A change package defines which prepared results must become official together.

These boundaries may overlap, but do not coincide. Design and manufacturing engineers can read combined contexts while completing their packages independently. Several publications can be prepared in one workspace. Closing a package must not destroy the context or a saved persistent revision preference.

See [[contexts and collaborative work|Selection-contexts]], [[change packages|Selection-change-package]] and [[iterations and restoration|Selection-iterations]].

## How a particular structure is formed

First, establish whether the operation reads an existing historical basis or builds a live structure. An existing snapshot is not recalculated. A live structure involves four distinct questions:

1. Which positions are required by the configuration, and which eligible option has the user chosen?
2. Which engineering revision of each selected object is needed?
3. Which content within that revision may be read?
4. Is the complete resulting set compatible for the stated purpose?

Choosing an alternative sometimes requires first establishing the revision of the **original** component: the replacement authorization may belong specifically to it. After a replacement object is chosen, its revision is determined by the same shared mechanism. The system must not borrow an authorization from a neighboring revision or secretly search for other revisions until it obtains a compatible answer.

```mermaid
flowchart TD
    A["Declare the purpose and inputs"] --> B["Determine required positions and options"]
    B --> C["Select engineering revisions"]
    C --> D["Select their content"]
    D --> E{"Is the set eligible?"}
    E -->|"Yes"| F["Show the result and its basis"]
    E -->|"No or not established"| G["Show the obstacle and permitted actions"]
```

This diagram assigns responsibilities; it is not a universal execution order for every rule. An authorization dependent on the original revision is read after that revision is established. Checks requiring exact properties of selected components run after content selection.

In the production selection profile, effectivity precedes the context, followed by the active persistent revision preference and the rule. In a separate Interlink editing selection profile, the context may precede effectivity. The profile is selected explicitly and retained in the explanation; this is not an accidental difference between windows. See [[what changed in selection|Selection-overview]].

## Three practical situations

### A serial-production gearbox and a prototype reinforced housing

Housing revision B is effective for gearbox series 145. A designer creates revision C for a reinforced variant and works on its copy. A production calculation using the production selection profile continues to select B through effectivity. The editing selection profile, with an explicitly specified context, may show the working content of C for development. Visibility of working material is authorized separately; its existence in a colleague's work does not change the serial-production calculation.

### Two positions using the same part

The same seal family is used on a pump's suction and discharge flanges. A persistent revision preference for B is saved at the first position, and for D at the second. The system retains both decisions and explains them by position. Assigning one revision to the entire object in a context is a different mechanism; in the production selection profile, it may override both position preferences. The user must see why this result occurred.

### A machine handed over to production

A machine set includes mechanical equipment, a cabinet, drive software and cables. Their revisions are individually eligible, but the selected content of the new firmware requires a different controller. The complete check identifies incompatibility; the system does not secretly substitute old firmware. Following an explicit engineering decision, an exact set is issued. Its snapshot is retained through subsequent changes, and actual installation of parts is recorded separately from authorization to use them.

## What the user receives and how to accept the result

A position needs two understandable explanations: “why this revision was selected” and “why this content is shown”. For example: “revision D is preferred at the discharge flange; its accessible working copy is shown”. The chosen option, effectivity conditions and compatibility result are displayed separately.

Acceptance must demonstrate that different positions and contexts are not mixed, saving does not stand in for publication, a revision pin does not change the engineering revision, and a snapshot is not recalculated. Complete coverage of mandatory scenarios is verified against real deployments: rules, customizations and disputed parameter combinations are not assumed to be known in advance.

Full reading path: [[revision selection by scenario|Version-selection-guide]], [[approved replacements|Allowed-replacements]], [[compatibility matrices|Compatibility-matrices]], [[current state and roadmap|Current-state-and-roadmap]].
