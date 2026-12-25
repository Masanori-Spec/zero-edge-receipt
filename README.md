# ZeroEdgeReceipt

[配布ZIPをダウンロード](./ZeroEdgeReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline zero-weight edge migration audit for bounded sparse bipartite assignment graphs.** MIT · Python 3.10+ standard library · no account, network or native dependencies for the CLI.

日本語（配布ZIP内: `README.ja.md`） · Sources and validation（配布ZIP内: `VALIDATION.md`）

## Why

A zero setup cost may mean an allowed assignment, not a missing edge. SciPy sparse maximum bipartite matching treats stored zeros as edges, whereas its minimum-weight full matching drops explicit zero weights. A zero-valued edge can be lost even if an earlier structural check says a complete assignment exists. Dropping it can make a formerly complete graph infeasible, change the optimum, or change which assignments are tied for optimality.

Adding one uniform constant to **every stored edge** is a documented workaround, but it must leave every encoded edge nonzero and representable. If several graphs share a common storage contract, their permitted shifts can conflict. This tool diagnoses structural vs zero-dropped graph outcomes, counts exact optimal matchings and per-edge/vertex participation, finds a minimum-magnitude common nonzero shift under an explicit dtype/range contract, and exports interoperable Matrix Market coordinates with a bound CSR proposal. No real work assignment is made.

## Quick start

Unzip and run from the package directory:

    python zero_edge.py plan examples/zero-drop-cost/contract.json --output reviewed.json > receipt.json
    python zero_edge.py check examples/zero-drop-cost/contract.json reviewed.json > checked.json
    python zero_edge.py export examples/zero-drop-cost/contract.json reviewed.json cost-flip --output shifted.mtx

The synthetic cost-flip graph has two zero-weight diagonal edges and nonzero cross edges of weights 3 and 4. Structural optimum is cost 0; dropping zeros forces a cost-7 matching. With the permitted range -3..3, the tool picks -1 (tie-break before +1), retaining all edges and shifting the full two-edge matching cost from 0 to -2. Subtract 2 × (-1) to recover 0.

Already included native results can be verified:

    python zero_edge.py check-match examples/zero-drop-cost/contract.json reviewed.json cost-flip examples/zero-drop-cost/0-native-matching.json

Return codes: 0 ready/verified; 2 valid contract with no complete safe proposal, or validly formatted matching that fails graph/cardinality/optimality verification; 1 invalid input, proposal, or I/O. Plan does not emit a proposal on hold. No existing output file is overwritten. Shell redirection may itself overwrite a prior path, so use new paths.

## Contract

Example:

    {
      "dtype":"int8",
      "offset_range":[-3,3],
      "graphs":[{
        "id":"station-slots",
        "rows":["task-a","task-b"],
        "columns":["slot-a","slot-b","slot-c"],
        "objective":"min",
        "edges":[
          {"row":"task-a","column":"slot-a","weight":0},
          {"row":"task-a","column":"slot-c","weight":5},
          {"row":"task-b","column":"slot-b","weight":0}
        ]
      }]
    }

- rows/columns are explicitly ordered vertex labels, unique within each partition. The order defines matrix row/column indices. Labels are 1..48 ASCII letters, digits, underscore, hyphen or dot, starting alphanumeric.
- Edges are explicitly stored coordinate/weight triples. Omitted coordinates are forbidden, while a listed zero is allowed. Duplicate coordinates are refused (no implicit COO summation). Zero provenance lost in a dense numeric matrix cannot be recovered; supply the original structural edge inventory. Only integer weights are allowed, -1,000,000..1,000,000.
- Graph objective is min or max; always maximize cardinality first. A full matching matches every vertex of the smaller partition, not necessarily every larger-partition vertex. Graphs with deficient cardinality are held; their optimal maximum-cardinality diagnostic does not claim the SciPy full solver can produce that partial matching.
- dtype is int8, int16, int32 or int64 for encoded stored data. Effective range is intersection of the signed dtype range with [-1,000,000,1,000,000] (deliberately conservative for bounded exact-integer experiments). offset_range is the inclusive integer range within ±2,147,483,647. A **single** shift applies to every edge of every graph. Uniform shifts preserve objectives and ties only for equal-sized matchings; they do not justify comparing differently sized matching costs.
- 1..6 graphs; 1..12 vertices per side; smaller side ≤8; ≤96 edges per graph; ≤1 MB JSON input. Invalid dtype, weights, duplicate labels, unknown vertices, duplicate edges, overlapping or invalid keys and nonfinite JSON are refused. No personal data is necessary; examples use synthetic machine/task-slot labels.

## Evidence and proposal

For each graph the receipt contains the structural and deliberately zero-dropped maximum-cardinality/best-cost outcomes, whether full, number of optimum matchings, a deterministic canonical matching, per-edge optimal occurrence counts (mandatory = all, optional = some, never = none), per-vertex matched/unmatched counts, and drift. If not full it gives a Hall witness: subset of vertices on the smaller side and all its neighboring vertices, with neighbor deficit. These classifications are for the maximum-cardinality optimum of each respective graph; where cardinality changes, the raw solver would fail rather than return that diagnostic partial matching.

If the graph has 8 tasks and 12 compatible slots and all costs are zero, every one of 12P8 = 19,958,400 full injections is optimal. Every edge occurs in some but not all optima. The tool counts those exactly without enumerating all injections.

The shift evidence contains the feasible signed dtype-range intersection and offsets forbidden because at least one stored weight would become zero. Among feasible offsets, minimize absolute value then numeric value. If no safe common shift or any graph is deficient, plan holds.

A ready proposal contains the canonical contract SHA-256, dtype, shift, ordered labels, shape and exact CSR arrays (indptr, indices, data) for each graph. Check re-derives the minimum proposal and checks equality including JSON types; it rejects tampering. Export produces **1-indexed Matrix Market coordinate integer general** in original row/column label order. Matrix Market does not encode the original dtype or labels; keep the associated proposal. A missing coordinate remains missing. Never add the offset to a dense matrix, since this would create forbidden edges.

## Consume and verify with SciPy

The CLI above is standard-library only. If your established workflow has SciPy and NumPy installed, an example consumer is:

    import json, numpy as np
    from scipy.io import mmread
    from scipy.sparse.csgraph import min_weight_full_bipartite_matching

    proposal = json.load(open("reviewed.json", encoding="utf-8"))
    graph = proposal["graphs"][0]
    mat = mmread("shifted.mtx").tocsr().astype(proposal["dtype"])
    row, col = min_weight_full_bipartite_matching(mat, maximize=graph["objective"]=="max")
    pairs = [[graph["rows"][int(i)], graph["columns"][int(j)]] for i,j in zip(row,col)]
    with open("actual-matching.json","x",encoding="utf-8") as f:
        json.dump(pairs,f)

    # Then run:
    # python zero_edge.py check-match ... reviewed.json cost-flip actual-matching.json

The receipt/check-match reports exact original and shifted totals as Python integers. An actual full matching that uses declared edges, does not reuse vertices and has the optimal original total is accepted even if it is not canonical. SciPy may choose any optimum. Do not interpret optional/mandatory as policy permission; the tool is only a graph/weight audit.

## Testing and limits

The production DP enumerates states over a bitmask of the larger side and the position of the smaller side, and counts optimum completions and per-edge participation using prefix/suffix counts on optimum transitions. It does not enumerate an unbounded industrial assignment problem. The independent oracle enumerates row assignments with duplicate-column rejection, brute-checks finite offset ranges, uses a formula for the dense 8×12 complete graph, and validates Hall witnesses. Native verification uses SciPy sparse structural matching, raw and shifted weighted matching, dense linear assignment with missing coordinates as ±infinity, and native dense forced/excluded-edge checks. Actual export is read back by SciPy mmread and a real native solver result is sent through the check-match CLI. See verification/ and VALIDATION.md.

    python -B tests/oracle.py
    python -B tests/oracle.py --pure
    python -B tests/guards.py
    python -B tests/fixtures.py

Move included examples aside before rebuilding fixtures in a fresh copy. Native tests require existing NumPy/SciPy; the CLI and --pure oracle do not. This profile does not implement floating point costs, arbitrary multiplicities or constraints, non-full SciPy min-cost matching, huge graphs, optimization beyond this exact bounded assignment, actual external assignments, or restoration of already missing edges. Only actual tested SciPy versions and synthetic graphs are verified.
