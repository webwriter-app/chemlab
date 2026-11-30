<!-- webwriter:metadata:start -->
# Chemlab (`@webwriter/chemlab@2.2.0`)
[License: MIT](LICENSE) · Version 2.2.0 · `npm install @webwriter/chemlab`

Build molecules, explore the periodic table, and simulate chemistry experiments.
<!-- webwriter:metadata:end -->

<!-- webwriter:manual:start -->
## Linking widgets

Widgets on one page link by `id`: `<webwriter-chemlab-molecule-builder id="mb" element-source-id="pt" lab-id="lab">` takes elements from `<webwriter-chemlab-periodic-table id="pt">` and sends structures to `<webwriter-chemlab id="lab" molecule-builder-id="mb">`.

## Lab layout

Geometry decides what is in what. The view zooms to fit, so only relative positions matter. Sizes (w×h mm): electrode 15×75, bridge 120×60, label 100×22, meter 90×106, source 120×76, 100 mL beaker 52×72, 250 mL beaker 73×98, 25 mL burette 51×599 (50 mL: 55×812).

- An electrode is in the vessel that contains its centre or lower end (y + 35 mm); only the part below the liquid surface counts.
- A salt bridge needs both legs, at x ± 45 mm and ending at y + 28 mm, in the liquid of two vessels.
- A beaker's liquid surface rises almost linearly with vol / capacity from its floor, 0.45 h below its centre, to 0.37 h above the centre (h its height).
- A burette pours into the vessel below it that overlaps it horizontally and whose rim is below the burette's lower end.

The examples "types of titration" and "electrochemistry" hold working layouts: titrations, a Daniell cell with its label above the voltmeter, electrolysis, and a strip to drop into a solution.

The examples "titration" and "battery" use older forms: no `layoutScale` (titration), electrode `material` instead of `variantId` (battery), and empty strings or `null` for unused keys. They still load; write the current forms.
<!-- webwriter:manual:end -->

<!-- webwriter:reference:start -->
## Usage
Each widget is a custom element with a script and a stylesheet. From a CDN:

```html
<link href="https://cdn.jsdelivr.net/npm/@webwriter/chemlab/dist/widgets/webwriter-chemlab.css" rel="stylesheet">
<script type="module" src="https://cdn.jsdelivr.net/npm/@webwriter/chemlab/dist/widgets/webwriter-chemlab.js"></script>
<webwriter-chemlab></webwriter-chemlab>
```

With a bundler, run `npm install @webwriter/chemlab` and import `@webwriter/chemlab/widgets/webwriter-chemlab.js`.

## `ChemLab` (`<webwriter-chemlab>`)

Virtual chemistry lab bench for titrations, mixing and reactions in solution,
galvanic cells and electrolysis, with live pH, voltage and current readings
and diagrams. The author's setup (species, solutions, glassware, electrodes,
meters, wiring) is its data block; without one the bench starts empty.
Learners can always add glassware, devices and catalogue chemicals from the
side panel.

| Name (Attribute Name) | Type | Description | Default |
| :-- | :-- | :-- | :-- |
| `thumbnailbadges` | `boolean` | Debug aid: labels each structure thumbnail with the renderer that drew it. Leave it off in learning material. | `false` |
| `showTitrationMarkers` (`show-titration-markers`) | `boolean` | Shows learners the equivalence, neutral and half-equivalence points on pH–volume diagrams of a titration; authors always see them. Every vessel reports its pH without a probe. Diagrams are not part of the setup: while a burette runs, the lab suggests the pH–volume diagram to the learner. The points are read from the recorded curve, so the equivalence point appears only once its volume has been added: give the burette more titrant than the equivalence volume. | `false` |
| `hideComponentPalette` (`hide-component-palette`) | `boolean` | - | `false` |
| `hideChemicalPalette` (`hide-chemical-palette`) | `boolean` | - | `false` |
| `hideObjectActions` (`hide-object-actions`) | `boolean` | - | `false` |
| `hideDiagramSystem` (`hide-diagram-system`) | `boolean` | - | `false` |
| `moleculeBuilderId` (`molecule-builder-id`) | `string` | `id` of the Molecule Builder on the page that shows this lab's species in 3D. Empty: the page's builder, if there is exactly one. | `""` |

**Data block:** The bench setup: species, solutions, and glassware and devices with their positions and wiring.

<details>
<summary>JSON Schema</summary>

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://cdn.jsdelivr.net/npm/@webwriter/chemlab@2/schemas/lab.schema.json",
  "title": "Chemistry lab setup",
  "description": "The data block of <webwriter-chemlab>: species, the solutions made of them, and the glassware and devices on the bench. Every key is optional; without them the bench starts empty. The lab rewrites the block as authors edit; leave out the keys it writes.",
  "type": "object",
  "properties": {
    "layoutScale": {
      "description": "Write 1. Without it, a setup counts as older and every pos is multiplied by 1.5.",
      "const": 1
    },
    "availableMolecules": {
      "description": "The species the solutions are made of. List only starting chemicals: the lab derives ions and products and recognises a species by its structure, so give the real connectivity.",
      "type": "array",
      "items": {
        "$ref": "#/$defs/molecule"
      }
    },
    "availableMixtures": {
      "description": "Named solutions that glassware holds.",
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "name",
          "content"
        ],
        "properties": {
          "name": {
            "description": "Name shown to learners, in the document's language; glassware `content` refers to it.",
            "type": "string"
          },
          "content": {
            "description": "\"formula:mol per litre\" per species, water included, e.g. [\"OH2:55.509\",\"Cu2+:0.1\",\"SO42-:0.1\"].",
            "type": "array",
            "items": {
              "type": "string",
              "pattern": "^[^:]+:[0-9]*\\.?[0-9]+([eE][-+]?[0-9]+)?$"
            }
          }
        }
      }
    },
    "availableComponents": {
      "description": "Glassware and devices on the bench.",
      "type": "array",
      "items": {
        "$ref": "#/$defs/component"
      }
    },
    "invComponents": {
      "description": "Palette entries hidden from learners: types or variant ids, e.g. [\"source\", \"beaker:1000ml\"].",
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "chemicalPermissions": {
      "description": "Set in the editor: limits on the learners' catalogue by catalogue name (German) or saved key. Unlisted chemicals are offered at their initial concentration.",
      "type": "object",
      "additionalProperties": {
        "type": "object",
        "properties": {
          "blocked": {
            "description": "Hides the chemical.",
            "const": true
          },
          "concentrations": {
            "description": "Concentrations offered, in mol/L.",
            "type": "array",
            "items": {
              "type": "number",
              "exclusiveMinimum": 0
            }
          }
        }
      }
    },
    "builderReferences": {
      "description": "Written by the lab: up to 30 compounds from the Molecule Builder, each {key, structure, facts, stockConcentration, phase}.",
      "type": "array",
      "items": {
        "type": "object"
      }
    },
    "savedVesselMixtures": {
      "description": "Written by the lab: vessel contents saved to the chemical panel, each {key, name, recipe}.",
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "key",
          "name",
          "recipe"
        ]
      }
    }
  },
  "$defs": {
    "molecule": {
      "description": "A molecule or ion. Weak acids and bases (acetic acid, ammonia) have covalent bonds only.",
      "type": "object",
      "required": [
        "formula",
        "atoms"
      ],
      "properties": {
        "formula": {
          "description": "Unique key that mixtures use, e.g. \"OH2\".",
          "type": "string"
        },
        "name": {
          "description": "Display name.",
          "type": "string"
        },
        "atoms": {
          "description": "Every atom, hydrogens included, as lowercase English element names (\"sulfur\", \"aluminium\").",
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "string",
            "pattern": "^[a-z]+$"
          }
        },
        "bonds": {
          "description": "\"i-j:type:order\": 0-based atom indices; type covalent, ionic, or acidbase for the bond that splits completely in water, found only in strong acids and bases (H–Cl, Na–O in NaOH); the O–H of a weak acid is covalent, and the lab derives its partial dissociation from its pKa data. Order 1–3.",
          "type": "array",
          "items": {
            "type": "string",
            "pattern": "^\\d+-\\d+:(covalent|ionic|acidbase):[1-3]$"
          }
        },
        "charges": {
          "description": "Charge per atom, e.g. [2] for Cu2+.",
          "type": "array",
          "items": {
            "type": "integer"
          }
        },
        "aqueousAcidBase": {
          "description": "pKa data the lab's table lacks; ignored unless valid. The table covers HCl, HNO3, H2SO4, H3PO4, H2CO3, H2S, HF, boric, formic, acetic, propanoic, lactic, oxalic, malonic, tartaric, citric, cyanoacetic and benzoic acid, glycine, ammonia, NaOH, KOH and common metal ions.",
          "type": "object",
          "required": [
            "pKa",
            "step"
          ],
          "properties": {
            "pKa": {
              "description": "Successive pKa values, ascending.",
              "type": "array",
              "minItems": 1,
              "maxItems": 8,
              "items": {
                "type": "number",
                "minimum": -20,
                "maximum": 35
              }
            },
            "step": {
              "description": "Protons lost from the fully protonated form.",
              "type": "integer",
              "minimum": 0
            }
          }
        }
      }
    },
    "component": {
      "description": "One piece of equipment. Keys for other types are ignored.",
      "type": "object",
      "required": [
        "type",
        "pos"
      ],
      "properties": {
        "type": {
          "description": "Bridge is a salt bridge, Source a power supply.",
          "type": "string",
          "pattern": "^([Bb]eaker|[Ff]lask|[Tt]esttube|[Bb]urette|[Ee]lectrode|[Bb]ridge|[Gg]as[Cc]ollector|[Ll]abel|[Vv]oltmeter|[Aa]mmeter|[Mm]ultimeter|[Ss]ource|[Cc]able)$"
        },
        "variantId": {
          "description": "Size or material for the type. An electrode variant is its metal, so the metal needs no species; she and calomel are reference electrodes.",
          "type": "string",
          "pattern": "^(beaker:(50|100|250|400|600|1000)ml|flask:(50|125|250|500|1000)ml|burette:(10|25|50)ml|testtube:(5|10|15|20)ml|electrode:(carbon|platinum|gold|silver|copper|lead|tin|iron|nickel|cobalt|chromium|zinc|aluminum|magnesium|antimony|she|calomel)|source:(compact|large)|(voltmeter|ammeter|multimeter|bridge|gascollector|label):standard|cable:(banana|crocodile|mixed))$"
        },
        "pos": {
          "description": "Centre [x, y] in mm, y pointing down.",
          "type": "array",
          "minItems": 2,
          "maxItems": 2,
          "items": {
            "type": "number"
          }
        },
        "content": {
          "description": "Glassware: `name` of its mixture; empty for none.",
          "type": "string"
        },
        "vol": {
          "description": "Glassware: litres of the mixture (0.02 = 20 mL), at most the capacity. Write it with every `content`; 0 or null leaves the glassware empty.",
          "type": [
            "number",
            "null"
          ]
        },
        "capacityMl": {
          "description": "Glassware: capacity in mL, if not the variant's.",
          "type": "number"
        },
        "stepVolumeMl": {
          "description": "Burette: mL per drop step (default 0.1).",
          "type": "number",
          "exclusiveMinimum": 0
        },
        "doses": {
          "description": "Written by the lab: catalogue chemicals poured in, as {recipe, volumeMl}.",
          "type": "array",
          "items": {
            "type": "object",
            "required": [
              "recipe",
              "volumeMl"
            ]
          }
        },
        "connections": {
          "description": "Indices of the devices it is wired to; one side of a wire is enough. Each wire takes the first free terminal of its devices, in the order the entries name the wires (lowest entry first), so list the wires on the meter or source alone to make its list its terminal order. A meter's first terminal is its + post, so readings are signed (Daniell cell, copper first: +1.1 V); for a source see polarity. A Cable lists the device at each end, null if free.",
          "type": "array",
          "items": {
            "type": [
              "integer",
              "null"
            ],
            "minimum": 0
          }
        },
        "voltage": {
          "description": "Source: voltage in V.",
          "type": [
            "number",
            "string"
          ]
        },
        "current": {
          "description": "Source: current limit in A (0 = none); in current mode, the current it forces.",
          "type": [
            "number",
            "string"
          ]
        },
        "polarity": {
          "description": "Source: 1 or -1 puts the electrode on its first terminal on the plus or minus pole; else the lab chooses.",
          "enum": [
            1,
            -1,
            0
          ]
        },
        "sourceMode": {
          "description": "Source: current makes it force `current` up to `complianceVoltage`.",
          "enum": [
            "voltage",
            "current"
          ]
        },
        "complianceVoltage": {
          "description": "Source in current mode: highest voltage in V (default 30).",
          "type": "number"
        },
        "meterMode": {
          "description": "Multimeter: what it reads.",
          "enum": [
            "voltage",
            "current"
          ]
        },
        "rcSettings": {
          "description": "Meters: charging transient of a circuit without ion path; null turns it off.",
          "type": [
            "object",
            "null"
          ],
          "required": [
            "capacitance",
            "seriesResistance"
          ],
          "properties": {
            "capacitance": {
              "description": "In F.",
              "type": "number",
              "exclusiveMinimum": 0
            },
            "seriesResistance": {
              "description": "In Ω.",
              "type": "number",
              "minimum": 0
            },
            "cutoff": {
              "description": "End current in A.",
              "type": "number",
              "exclusiveMinimum": 0
            }
          }
        },
        "labelText": {
          "description": "Label: its text.",
          "type": "string"
        },
        "area": {
          "description": "Electrode: wetted area in cm²; default from the liquid level.",
          "type": "number"
        },
        "reference": {
          "description": "Electrode: fixed potential in V vs. SHE.",
          "type": "number"
        },
        "material": {
          "description": "Older electrodes: a `formula`, used without variantId.",
          "type": "string",
          "deprecated": true
        },
        "ends": {
          "description": "Cable: plug at each end.",
          "type": "array",
          "minItems": 2,
          "maxItems": 2,
          "items": {
            "enum": [
              "banana",
              "crocodile"
            ]
          }
        },
        "offsets": {
          "description": "Cable: each end's [x, y] from pos, in mm.",
          "type": "array",
          "items": {
            "type": "array",
            "items": {
              "type": "number"
            }
          }
        },
        "id": {
          "description": "Assigned on load; ignored.",
          "type": "number"
        }
      }
    }
  }
}
```

</details>

**Methods:**
- `resetCanvas()`: Returns the canvas to the layout the widget was embedded with. This is the learner's way back after trying things out; authoring keeps its own history in the worksheet, so the button only appears outside it. The measurements and diagrams of the abandoned run go with it, because their sources no longer exist.
- `reviewBuilderStructure(snapshot)`: Receives a structure that a Molecule Builder on the same page sends to this lab and opens it for review as a new chemical.

**Editing config:** `content: script?` · `label: Chemistry Lab`

## `ChemLabPeriodicTable` (`<webwriter-chemlab-periodic-table>`)

Interactive periodic table: learners select an element to see its data card
(properties, electron configuration, atom model), search, filter by family,
and colour the table by trends such as state of matter, radius,
electronegativity or ionization energy. It needs no children. A Molecule
Builder on the same page can take its selection (`element-source-id`).

| Name (Attribute Name) | Type | Description | Default |
| :-- | :-- | :-- | :-- |
| `initialElement` (`initial-element`) | `number \| null` | Atomic number (1–118) of the element selected when the page opens, e.g. `8` for oxygen. Without it, or with another value, none is selected. | `null` |
| `view` | `"auto" \| "table" \| "list"` | Layout: `auto` shows the grid and switches to a list below 680 px width, `table` always the grid, `list` always the list. Learners can switch it; other values mean `auto`. | `"auto"` |
| `pauseShellElectrons` (`pause-shell-electrons`) | `boolean` | Stops the electrons circling in the shell (Bohr) atom model of the data card, for a calmer display. | `false` |
| `hideFilters` (`hide-filters`) | `boolean` | - | `false` |
| `hideModes` (`hide-modes`) | `boolean` | - | `false` |
| `hideLayoutSwitch` (`hide-layout-switch`) | `boolean` | - | `false` |
| `hideInfo` (`hide-info`) | `boolean` | - | `false` |

**Properties:**
- `selectedAtomicNumber`: Currently selected atomic number, `null` when nothing is selected. Live property without attribute reflection. Invalid writes are ignored and keep the previous valid selection; a valid write dispatches no event.
- `effectiveView`: Layout actually rendered. A learner's temporary choice wins over the authored default. With the layout switch locked there is no way to choose one, so the authored layout is the only one the learner sees.
- `canAuthor`: Whether the viewer edits the worksheet. WebWriter marks the authoring view with `contenteditable`. A watched attribute change asks for a new render, so the locks follow the switch between authoring and learning without a reload.

**Events:**
- `chemlab:element-drag`: Picker mode inside the Molecule Builder only: a press on an element that may start dragging it onto the builder canvas.
- `chemlab:element-selection`: After a user action that changed the selection. `detail`: `{version: 1, atomicNumber: number | null, sourceId?: string}` (`sourceId` is the table's `id`).

**Other events:** `ELEMENT_SELECTION_EVENT`

**Methods:**
- `clearInitialElement()`: Removes the authored initial element. The native number option cannot always be cleared in the editor, so authors get an explicit action for it.

**Editing config:** `content: script?` · `label: Periodic Table`

## `ChemLabMoleculeBuilder` (`<webwriter-chemlab-molecule-builder>`)

Molecule builder with 3D and Lewis structure views: learners drag atoms from
a periodic-table palette, bond them, and see shape, electron pairs, charges
and formula; a catalogue offers molecules, ions and crystal lattices. An
optional data block opens it on one structure. It can take elements from a
periodic table and send structures to a ChemLab on the same page.

| Name (Attribute Name) | Type | Description | Default |
| :-- | :-- | :-- | :-- |
| `elementSourceId` (`element-source-id`) | `string` | `id` of a periodic table on the page whose selected element becomes the builder's current atom. Empty: no link. | `""` |
| `labId` (`lab-id`) | `string` | `id` of the ChemLab that receives structures the learner sends. Empty: the page's only lab; with several, the learner picks one. | `""` |
| `pauseShellElectrons` (`pause-shell-electrons`) | `boolean` | Stops the electrons circling in the shell (Bohr) atom model, for a calmer display. | `false` |
| `lockedView` (`locked-view`) | `ViewLock` | - | `"free"` |
| `hideElementPalette` (`hide-element-palette`) | `boolean` | - | `false` |
| `hideEditingTools` (`hide-editing-tools`) | `boolean` | - | `false` |
| `hideCanvasControls` (`hide-canvas-controls`) | `boolean` | - | `false` |
| `hideModelCard` (`hide-model-card`) | `boolean` | - | `false` |
| `hideSelectionCard` (`hide-selection-card`) | `boolean` | - | `false` |
| `hideDocumentActions` (`hide-document-actions`) | `boolean` | - | `false` |

**Data block:** Optional: the molecule or crystal it opens with, rewritten as learners edit.

<details>
<summary>JSON Schema</summary>

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://cdn.jsdelivr.net/npm/@webwriter/chemlab@2/schemas/structure.schema.json",
  "title": "Molecule Builder structure",
  "description": "The data block of <webwriter-chemlab-molecule-builder>: one molecule or crystal. An invalid block is not opened. Lengths are in Å. The builder rewrites the block as learners edit, adding catalogKey, representation and crystal metadata (bravais, spaceGroup, conditions, temperatureK).",
  "type": "object",
  "required": [
    "version",
    "kind",
    "name"
  ],
  "if": {
    "properties": {
      "kind": {
        "const": "crystal"
      }
    }
  },
  "then": {
    "required": [
      "cell",
      "sites"
    ]
  },
  "else": {
    "required": [
      "atoms",
      "bonds"
    ]
  },
  "properties": {
    "version": {
      "description": "Always 1.",
      "const": 1
    },
    "kind": {
      "description": "molecule: atoms and bonds; crystal: a unit cell with sites.",
      "enum": [
        "molecule",
        "crystal"
      ]
    },
    "name": {
      "description": "Name shown with the structure.",
      "type": "string",
      "maxLength": 160
    },
    "source": {
      "description": "Origin of the coordinates; keeps the saved Lewis layout as is.",
      "type": [
        "string",
        "null"
      ]
    },
    "atoms": {
      "description": "Molecule: at most 128 atoms.",
      "type": "array",
      "maxItems": 128,
      "items": {
        "allOf": [
          {
            "$ref": "#/$defs/identity"
          }
        ],
        "required": [
          "diagram",
          "position"
        ],
        "properties": {
          "diagram": {
            "description": "[x, y] in the Lewis view.",
            "$ref": "#/$defs/point",
            "maxItems": 2
          },
          "position": {
            "description": "[x, y, z] in 3D.",
            "$ref": "#/$defs/point",
            "minItems": 3
          }
        }
      }
    },
    "bonds": {
      "description": "Molecule: bonds, one per pair of atoms.",
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "from",
          "to",
          "order"
        ],
        "properties": {
          "from": {
            "description": "Atom id.",
            "type": "integer"
          },
          "to": {
            "description": "Another atom id.",
            "type": "integer"
          },
          "order": {
            "description": "Bond order.",
            "enum": [
              1,
              2,
              3
            ]
          },
          "kind": {
            "description": "Default covalent; ionic needs order 1.",
            "enum": [
              "ionic",
              "covalent"
            ]
          },
          "dative": {
            "description": "Dative bond; not ionic.",
            "const": true
          }
        }
      }
    },
    "geometry": {
      "description": "How positions were made: idealized, supplied or estimated. With neither it nor source, and every diagram at [0, 0], the builder computes positions and the Lewis layout itself.",
      "type": [
        "string",
        "null"
      ]
    },
    "repeatUnit": {
      "description": "Polymer repeat unit: 2 or more atom ids and the two of them it links on; ignored unless valid.",
      "type": "object",
      "required": [
        "atoms",
        "ends"
      ],
      "properties": {
        "atoms": {
          "description": "Atom ids.",
          "type": "array",
          "items": {
            "type": "integer"
          }
        },
        "ends": {
          "description": "Two of them.",
          "type": "array",
          "minItems": 2,
          "maxItems": 2,
          "items": {
            "type": "integer"
          }
        }
      }
    },
    "cell": {
      "description": "Crystal: unit cell.",
      "type": "object",
      "required": [
        "lengths",
        "angles"
      ],
      "properties": {
        "lengths": {
          "description": "a, b, c in Å.",
          "type": "array",
          "minItems": 3,
          "maxItems": 3,
          "items": {
            "type": "number",
            "minimum": 0.1,
            "maximum": 200
          }
        },
        "angles": {
          "description": "α, β, γ in degrees.",
          "type": "array",
          "minItems": 3,
          "maxItems": 3,
          "items": {
            "type": "number",
            "minimum": 1,
            "maximum": 179
          }
        }
      }
    },
    "sites": {
      "description": "Crystal: at most 128 sites, each at its own position.",
      "type": "array",
      "maxItems": 128,
      "items": {
        "allOf": [
          {
            "$ref": "#/$defs/identity"
          }
        ],
        "required": [
          "fractional"
        ],
        "properties": {
          "fractional": {
            "description": "Fractional coordinates, 0 ≤ value < 1.",
            "type": "array",
            "minItems": 3,
            "maxItems": 3,
            "items": {
              "type": "number",
              "minimum": 0,
              "exclusiveMaximum": 1
            }
          },
          "occupancy": {
            "description": "Occupied share, up to 1.",
            "type": "number",
            "exclusiveMinimum": 0,
            "maximum": 1
          },
          "ion": {
            "description": "Ion the site belongs to.",
            "type": "string"
          }
        }
      }
    }
  },
  "$defs": {
    "identity": {
      "type": "object",
      "required": [
        "id",
        "atomicNumber",
        "charge"
      ],
      "properties": {
        "id": {
          "description": "Unique positive integer.",
          "type": "integer",
          "minimum": 1
        },
        "atomicNumber": {
          "description": "Element.",
          "type": "integer",
          "minimum": 1,
          "maximum": 118
        },
        "charge": {
          "description": "Charge.",
          "type": "integer",
          "minimum": -8,
          "maximum": 8
        },
        "isotope": {
          "description": "Mass number, at least the atomic number.",
          "type": "integer",
          "maximum": 400
        }
      }
    },
    "point": {
      "type": "array",
      "minItems": 2,
      "maxItems": 3,
      "items": {
        "type": "number",
        "minimum": -10000,
        "maximum": 10000
      }
    }
  }
}
```

</details>

**Properties:**
- `canAuthor`: WebWriter's editing state. Locks are authored here and bind elsewhere.
- `view`: The view the canvas actually shows. A lock only binds outside authoring, so both representations stay editable, and a 3D lock falls back to the structure drawing when WebGL is unavailable.

**Methods:**
- `viewCatalogStructure(key)`: Shows a catalogue entry read-only, as a ChemLab on the page does when a learner opens one of its chemicals in the builder.
- `viewAtom(atomicNumber, model)`: Opens an isolated element from another widget on the worksheet.
- `viewStructure(snapshot)`: Shows a structure read-only, as a ChemLab on the page does for one of its species. The learner's own draft is kept.

**Editing config:** `label: Molecule Builder`

## Examples
Markup from the package's snippets: the most complete example of each widget variant, and one from each snippet. `…` marks a data URL shortened to its media type. Copy the structure and attribute encoding, then replace the content.

<details>
<summary>Example: titration: <code>&lt;webwriter-chemlab&gt;</code></summary>

```html
<webwriter-chemlab><script type="application/json" slot="data">{"availableMolecules":[{"formula":"OH2","atoms":["oxygen","hydrogen","hydrogen"],"bonds":["0-1:covalent:1","0-2:covalent:1"]},{"formula":"NaOH","atoms":["sodium","oxygen","hydrogen"],"bonds":["0-1:acidbase:1","1-2:covalent:1"]},{"formula":"HCl","atoms":["hydrogen","chlorine"],"bonds":["0-1:acidbase:1"]},{"formula":"NaCl","atoms":["sodium","chlorine"],"bonds":["0-1:ionic:1"]}],"availableMixtures":[{"name":"Salzsäure1M","content":["OH2:55.410","HCl:1"]},{"name":"Natronlauge1M","content":["OH2:55.410","NaOH:1"]}],"availableComponents":[{"type":"Beaker","content":"Salzsäure1M","vol":0.01,"pos":[512,505.390625],"voltage":"","current":"","material":"","connections":[],"id":0},{"type":"Burette","content":"Natronlauge1M","vol":0.02,"pos":[510,212.390625],"voltage":"","current":"","material":"","connections":[],"id":1}],"invComponents":[]}</script></webwriter-chemlab>
```

</details>

<details>
<summary>Example: types of titration: <code>&lt;webwriter-chemlab&gt;</code></summary>

```html
<webwriter-chemlab><script type="application/json" slot="data">
{
  "layoutScale": 1,
  "availableMolecules": [
    {"formula":"OH2","atoms":["oxygen","hydrogen","hydrogen"],"bonds":["0-1:covalent:1","0-2:covalent:1"]},
    {"formula":"HCl","atoms":["hydrogen","chlorine"],"bonds":["0-1:acidbase:1"]},
    {"formula":"NaOH","atoms":["sodium","oxygen","hydrogen"],"bonds":["0-1:acidbase:1","1-2:covalent:1"]},
    {"formula":"NH3","atoms":["nitrogen","hydrogen","hydrogen","hydrogen"],"bonds":["0-1:covalent:1","0-2:covalent:1","0-3:covalent:1"]},
    {"formula":"C2H4O2","atoms":["carbon","carbon","oxygen","oxygen","hydrogen","hydrogen","hydrogen","hydrogen"],"bonds":["0-1:covalent:1","1-2:covalent:2","1-3:covalent:1","0-4:covalent:1","0-5:covalent:1","0-6:covalent:1","3-7:covalent:1"]}
  ],
  "availableMixtures": [
    {"name":"Salzsäure1M","content":["OH2:55.509298","HCl:1"]},
    {"name":"Natronlauge1M","content":["OH2:55.509298","NaOH:1"]},
    {"name":"Ammoniaklösung1M","content":["OH2:55.509298","NH3:1"]},
    {"name":"Essigsäure1M","content":["OH2:55.509298","C2H4O2:1"]}
  ],
  "availableComponents": [
    {"type":"Beaker","content":"Salzsäure1M","vol":0.01,"variantId":"beaker:100ml","pos":[60,440]},
    {"type":"Burette","content":"Natronlauge1M","vol":0.02,"variantId":"burette:25ml","pos":[60,98]},
    {"type":"Label","pos":[60,496],"labelText":"HCl + NaOH"},
    {"type":"Beaker","content":"Salzsäure1M","vol":0.01,"variantId":"beaker:100ml","pos":[176,440]},
    {"type":"Burette","content":"Ammoniaklösung1M","vol":0.02,"variantId":"burette:25ml","pos":[176,98]},
    {"type":"Label","pos":[176,496],"labelText":"HCl + NH₃"},
    {"type":"Beaker","content":"Essigsäure1M","vol":0.01,"variantId":"beaker:100ml","pos":[292,440]},
    {"type":"Burette","content":"Natronlauge1M","vol":0.02,"variantId":"burette:25ml","pos":[292,98]},
    {"type":"Label","pos":[292,496],"labelText":"Essigsäure + NaOH"},
    {"type":"Beaker","content":"Essigsäure1M","vol":0.01,"variantId":"beaker:100ml","pos":[408,440]},
    {"type":"Burette","content":"Ammoniaklösung1M","vol":0.02,"variantId":"burette:25ml","pos":[408,98]},
    {"type":"Label","pos":[408,496],"labelText":"Essigsäure + NH₃"}
  ],
  "invComponents": []
}
</script></webwriter-chemlab>
```

</details>

<details>
<summary>Example: battery: <code>&lt;webwriter-chemlab&gt;</code></summary>

```html
<webwriter-chemlab><script type="application/json" slot="data">{"availableMolecules":[{"formula":"OH2","atoms":["oxygen","hydrogen","hydrogen"],"bonds":["0-1:covalent:1","0-2:covalent:1"]},{"formula":"Cu","atoms":["copper"],"bonds":[]},{"formula":"Zn","atoms":["zinc"],"bonds":[]},{"formula":"Cu2+Cl22-","atoms":["copper","chlorine","chlorine"],"bonds":["0-1:ionic:1","0-2:ionic:1"]},{"formula":"Zn2+Cl22-","atoms":["zinc","chlorine","chlorine"],"bonds":["0-1:ionic:1","0-2:ionic:1"]}],"availableMixtures":[{"name":"Kupferlösung1M","content":["Cu2+Cl22-:1","OH2:55.541"]},{"name":"Zinklösung1M","content":["Zn2+Cl22-:1","OH2:55.541"]}],"availableComponents":[{"type":"Beaker","content":"Kupferlösung1M","vol":0.2,"pos":[340,360],"voltage":"","current":"","material":"","connections":[],"id":0},{"type":"Beaker","content":"Zinklösung1M","vol":0.2,"pos":[460,360],"voltage":"","current":"","material":"","connections":[],"id":1},{"type":"Electrode","content":"","vol":null,"pos":[340,355],"voltage":"","current":"","material":"Cu","connections":[4],"id":2},{"type":"Electrode","content":"","vol":null,"pos":[460,355],"voltage":"","current":"","material":"Zn","connections":[4],"id":3},{"type":"Voltmeter","content":"","vol":null,"pos":[400,190],"voltage":"","current":"","material":"","connections":[2,3],"id":4},{"type":"Bridge","content":"","vol":null,"pos":[400,342],"voltage":"","current":"","material":"","connections":[],"variantId":"bridge:standard","id":5}],"invComponents":[],"layoutScale":1}</script>
</webwriter-chemlab>
```

</details>

<details>
<summary>Example: electrochemistry: <code>&lt;webwriter-chemlab&gt;</code></summary>

```html
<webwriter-chemlab><script type="application/json" slot="data">
{
  "layoutScale": 1,
  "availableMolecules": [
    {"formula":"OH2","atoms":["oxygen","hydrogen","hydrogen"],"bonds":["0-1:covalent:1","0-2:covalent:1"]},
    {"formula":"Cu2+","atoms":["copper"],"bonds":[],"charges":[2]},
    {"formula":"Zn2+","atoms":["zinc"],"bonds":[],"charges":[2]},
    {"formula":"Na+","atoms":["sodium"],"bonds":[],"charges":[1]},
    {"formula":"SO42-","atoms":["sulfur","oxygen","oxygen","oxygen","oxygen"],"bonds":["0-1:covalent:2","0-2:covalent:2","0-3:covalent:1","0-4:covalent:1"],"charges":[0,0,0,-1,-1]}
  ],
  "availableMixtures": [
    {"name":"Kupfersulfat 0,10 M","content":["OH2:55.509298","Cu2+:0.1","SO42-:0.1"]},
    {"name":"Zinksulfat 0,10 M","content":["OH2:55.509298","Zn2+:0.1","SO42-:0.1"]},
    {"name":"Natriumsulfat 0,50 M","content":["OH2:55.509298","Na+:1","SO42-:0.5"]}
  ],
  "availableComponents": [
    {"type":"Beaker","pos":[65,198],"variantId":"beaker:100ml","content":"Kupfersulfat 0,10 M","vol":0.08},
    {"type":"Beaker","pos":[185,198],"variantId":"beaker:100ml","content":"Zinksulfat 0,10 M","vol":0.08},
    {"type":"Electrode","pos":[48,190],"variantId":"electrode:copper","connections":[6]},
    {"type":"Electrode","pos":[202,190],"variantId":"electrode:zinc","connections":[6]},
    {"type":"Bridge","pos":[125,177],"variantId":"bridge:standard"},
    {"type":"Label","pos":[125,11],"labelText":"Daniell-Element"},
    {"type":"Voltmeter","pos":[125,79],"connections":[2,3]},
    {"type":"Beaker","pos":[125,438],"variantId":"beaker:100ml","content":"Natriumsulfat 0,50 M","vol":0.08},
    {"type":"Electrode","pos":[112,430],"variantId":"electrode:platinum","connections":[11]},
    {"type":"Electrode","pos":[138,430],"variantId":"electrode:platinum","connections":[11]},
    {"type":"Label","pos":[125,251],"labelText":"Wasser an Platin"},
    {"type":"Source","pos":[125,319],"voltage":3.2,"polarity":1,"connections":[8,9]},
    {"type":"Label","pos":[375,292],"labelText":"Zink in CuSO₄ ↓"},
    {"type":"Electrode","pos":[375,352],"variantId":"electrode:zinc"},
    {"type":"Beaker","pos":[375,438],"variantId":"beaker:100ml","content":"Kupfersulfat 0,10 M","vol":0.08}
  ],
  "invComponents": []
}
</script></webwriter-chemlab>
```

</details>

<details>
<summary>Example: periodic table: <code>&lt;webwriter-chemlab-periodic-table&gt;</code></summary>

```html
<webwriter-chemlab-periodic-table initial-element="8" view="auto"></webwriter-chemlab-periodic-table>
```

</details>

## Snippets
Examples and templates that WebWriter inserts as they are: Example: titration (`@webwriter/chemlab/snippets/Beispiel-Titration.html`), Example: types of titration (`@webwriter/chemlab/snippets/Beispiel-Titrationstypen.html`), Example: battery (`@webwriter/chemlab/snippets/Beispiel-Batterie.html`), Example: electrochemistry (`@webwriter/chemlab/snippets/Beispiel-Elektrochemie.html`), Example: periodic table (`@webwriter/chemlab/snippets/Beispiel-Periodensystem.html`).

*Attributes configure a widget in HTML; properties, methods and events are its JavaScript API. Editing config describes how [WebWriter](https://webwriter.app) treats the widget.*
<!-- webwriter:reference:end -->

---
*Generated with @webwriter/build@1.16.0*
