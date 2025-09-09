# autodock-centerGEN

Interactive **box-center generator** for AutoDock Vina using **PyMOL**. You click a few pocket residues, rename the selection to `pocket`, run a single command, and the script writes `center_x, center_y, center_z` (and a default `SIZE`) to a CSV. It then auto-loads the next receptor and repeats until done.

> Designed to pair with **[autodock-proteinPREP](https://github.com/Joey305/autodock-proteinPREP)** — use that repo to clean/convert proteins to **.pdbqt**, then drop those `.pdbqt` files into this repo’s `Receptors/` folder and run this tool to create a `vina_centers.csv` ready for Vina.

---

## What it does

* Loads each receptor **.pdbqt** from `./Receptors` (or your configured folder)
* You mark a binding pocket by making a PyMOL selection named **`pocket`**
* Script computes the **geometric center (centroid)** of all atoms in `pocket`
* Appends a row to **`vina_centers.csv`** with columns: `PDB_ID, X, Y, Z, SIZE` (Å; default size is 20)
* Automatically loads the **next** receptor so you can proceed quickly
* **Resumable**: if `vina_centers.csv` exists, any PDB IDs already present are skipped

---

## Repo layout

```
.
├── 2_CenterGen.py         # PyMOL script (run from within PyMOL)
├── Receptors/             # Put your .pdbqt files here (output from proteinPREP)
└── README.md
```

> You can rename or move `Receptors/` — just update the `receptor_dir` in `2_CenterGen.py`.

---

## Requirements

* **PyMOL 2.x** (open‑source or incentive build)
* A set of **.pdbqt** receptors (e.g., from **[autodock-proteinPREP](https://github.com/Joey305/autodock-proteinPREP)**)

Optional conda install for open‑source PyMOL:

```bash
conda create -n pymol -c conda-forge pymol-open-source
conda activate pymol
```

---

## Quick start (5 steps)

1. **Clone** and prepare receptors

```bash
git clone https://github.com/Joey305/autodock-centerGEN.git
cd autodock-centerGEN
# Put your cleaned/converted .pdbqt files into ./Receptors
```

2. **(Optional) Configure** paths/names in `2_CenterGen.py`

```python
# Top of the script
receptor_dir = "./Receptors"     # folder with .pdbqt files
output_csv   = "vina_centers.csv" # output file written/updated by the tool
```

3. **Launch PyMOL** and **run** the script

```
PyMOL> run 2_CenterGen.py
```

You’ll see the first receptor loaded and a prompt like:

```
📌 Loaded <name>.pdbqt. Please define a selection named 'pocket' and then run: center_this()
```

4. **Mark the pocket** quickly

* Click several pocket residues (ctrl/shift‑click accumulates to the default selection `sele`)
* Then rename the selection to `pocket`:

```
PyMOL> set_name sele, pocket
```

(Alternatively you can write your own selection, e.g. `select pocket, byres (chain A and resi 50+53+143)`)

5. **Write the center & advance**

```
PyMOL> center_this()
```

This appends a CSV row, prints the center, and auto‑loads the next receptor. Repeat steps **4–5** until you see:

```
🎉 All receptors processed!
```

---

## Output schema

A CSV named `vina_centers.csv` is (created if needed and) appended as you go:

| PDB\_ID                           | X      | Y      | Z      | SIZE |
| --------------------------------- | ------ | ------ | ------ | ---- |
| 6KJM\_frame4.converted.pdbqt      | 40.624 | 45.413 | 52.446 | 20   |
| AF\_BUB1B\_frame2.converted.pdbqt | 36.139 | 50.023 | 30.887 | 20   |

* **Units:** Ångströms
* **`SIZE`** is a single edge length used when you want cubic boxes for Vina (use it as `size_x=size_y=size_z=SIZE`). Change the default by editing the `writer.writerow([... , 20])` line in `center_from_selection()`.

---

## Using the CSV with Vina

You can parse this CSV to drive batch runs. Example (bash + `awk`):

```bash
while IFS=, read -r pdb x y z size; do
  [[ "$pdb" == "PDB_ID" ]] && continue  # skip header
  vina \
    --receptor "Receptors/${pdb}" \
    --ligand my_ligand.pdbqt \
    --center_x "$x" --center_y "$y" --center_z "$z" \
    --size_x "$size" --size_y "$size" --size_z "$size" \
    --out "outputs/${pdb%.pdbqt}_out.pdbqt"
done < vina_centers.csv
```

---

## Script internals & behavior

Key configuration at the top of `2_CenterGen.py`:

```python
receptor_dir = "./Receptors"
output_csv   = "vina_centers.csv"
```

Processing logic:

* Gathers `*.pdbqt` in `receptor_dir`
* Reads existing `vina_centers.csv` (if present) to build a **processed set** and **skip duplicates**
* For each unprocessed receptor:

  * `cmd.reinitialize()` to clear the scene
  * `cmd.load()` the receptor as `<basename>` (object name)
  * Waits for you to define a `pocket` selection
  * Computes centroid of all atoms in `pocket`
  * Appends a row: `["<basename>.pdbqt", X, Y, Z, 20]`
  * Loads the next receptor

**Common messages**

* `❌ No atoms in selection 'pocket'` → Your selection is empty or not named `pocket`.
* `🎉 All receptors processed!` → You’re done; every `*.pdbqt` has a CSV row.

---

## Tips

* **Speed:** You don’t need to be perfect — picking 3–10 representative pocket residues is typically sufficient for a good box center.
* **Selections:** If you prefer commands, try e.g. `select pocket, byres (name CA within 6 of resn LIG)` (if a ligand exists) or any expression you like, then `center_this()`.
* **Resuming:** Delete any mistaken rows from `vina_centers.csv` and re‑run `run 2_CenterGen.py` — the script will only process receptors **not** listed in the CSV.
* **Box size:** If you’re docking very large ligands/peptides, increase `SIZE` in the script or later when invoking Vina.

---

## Troubleshooting

* **PyMOL can’t find the script** → Make sure your working directory in PyMOL is this repo’s folder (`cd` in the PyMOL command line or start PyMOL from the folder).
* **Nothing happens after `center_this()`** → Ensure you renamed the selection to `pocket` and that it contains atoms (`count_atoms pocket`).
* **Units/origin confusion** → This uses the coordinates as-is from your `.pdbqt`. If you pre‑aligned structures, the CSV centers reflect that alignment.

---

## Why not compute a box automatically?

Automated pocket detection is possible, but in many workflows a human can pick a meaningful region (orthosteric/allosteric site, interface patch, etc.) in seconds. This tool is intentionally minimal and interactive to fit that use‑case.

---

## Upstream pairing

* **Protein prep & PDBQT conversion**: **[autodock-proteinPREP](https://github.com/Joey305/autodock-proteinPREP)** — batch/interactive receptor cleaning and PDBQT conversion (with altLoc handling). Use its output folder (`*_PDBQT_Converted/`) as the input to `Receptors/` here.

---

## License

MIT — see `LICENSE.md`.

---

## Acknowledgements

* PyMOL (Schrödinger; open‑source builds via conda‑forge)
* The **autodock-proteinPREP** repo for upstream receptor prep

---

## Changelog

* v0.1.0 — Initial public release (interactive centroid writer, resumable CSV, simple size handling)

