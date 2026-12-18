# Scaling agentic discovery reveals anomalous biological phenomena

Source: 2f8597c2309bb90e3d0ff585508583bc4a045f3b.pdf (sha256 ebfa569e18e4), read as pdf (pdf-inspector 1.25.2, https://crates.io/crates/pdf-inspector/1.25.2, pdf2md sha256 330714785c3f); paper-map 0.2.0. Ids are those of paper_map.json: parts (a3, p12, fig2), links (L42), findings (F3), topics (T2).

## The argument

Scaling agentic discovery reveals anomalous biological phenomena

Summarised from the computed links; 19 boxes, 19 arrows kept, 0 refused by the check.

Arrow meanings:
- **rests on**: Support — the source claim or result depends on the target evidence, result, or data as its basis (counts in a claim's support chain).
- **made by**: Provenance — the source result, figure, or evidence was produced by the target method or procedure (counts in a claim's support chain).
- **uses**: Input or dependency — the source method, analysis, or result draws on the target dataset, cohort, tool, or resource (counts in a claim's support chain).
- **discusses**: Commentary — the source interprets, qualifies, compares, or frames the target without establishing it (not treated as evidential support).
- **lacks**: Gap — the source claim is missing the target evidence, check, or detail, backed by a computed finding (F…).

### C1 (claim): AI agents can exercise expert judgment to uncover new biology at scale [a2]
> Here, we show that AI agents can exercise this judgment to uncover new biology at scale.

- discusses X1 (claim): Discussion: agents now use data faster than it accumulates [p55, p56] — The headline claim is restated in the Discussion's framing rather than shown by one result. (links L191)
  - discusses E1 (evidence): About 2.3 million leads from three main campaigns (Fig. 1) [p7, p8, p9, p10, p11, fig1] — The Discussion interprets the scale of lead generation. (links L323)
    - made by M1 (method): Research campaigns: Claude agents writing and running code in a sandbox [p64] — The leads were produced by the agent research campaigns described in Methods. (links L213 L214 L219)
    - made by M3 (method): VIA-align, agent-built structure aligner, run on 2.27 million structures [p69, p70] — The third campaign's 73,000 leads came from all-by-all VIA-align comparisons. (links L216 L217)
    - made by M6 (method): Lead flagging, rubric rating and time-course sampling of leads [p72, p74, p76] — The 331,000 promising leads were those flagged and scored by the ranking procedure. (links L212)
    - uses D1 (data): FLSHclust: 127,994 repeat-associated protein clusters [p67] — The second campaign explored the published FLSHclust clusters. (links L220)
  - discusses E4 (evidence): Controlled 24-h runs: Model 7 gives most top-rated leads (Fig. 4) [p31, p32, p33, fig3] — The Discussion interprets the controlled scaling results. (links L324)
    - made by M2 (method): Controlled campaigns: six models, no human input, Model 7 grading [p97, p98, p99, p102] — The model comparison comes from the controlled campaigns and their grading. (links L258 L260)
  - discusses E5 (evidence): Lead rate rose about 10-fold once Model 7 was used (Fig. 2) [p12, p14, fig2] — The Discussion interprets the improvement across models. (links L326)
    - made by M2 (method): Controlled campaigns: six models, no human input, Model 7 grading [p97, p98, p99, p102] — The time-course ratings use the same Model 7 grading and model comparison. (links L223 L225)
    - made by M6 (method): Lead flagging, rubric rating and time-course sampling of leads [p72, p74, p76] — The before-and-after comparison weights a stratified sample of flagged leads. (links L222)

### C2 (claim): Agents recorded millions of leads across four biological data types [a3]
> Exploring genomes, transcriptomes, proteomes, and protein structures, Claude agents recorded millions of research leads.

- rests on E1 (evidence): About 2.3 million leads from three main campaigns (Fig. 1) [p7, p8, p9, p10, p11, fig1] — The count of leads across data types is reported in the lead-generation results and Fig. 1. (links L193 L194)
  - made by M1 (method): Research campaigns: Claude agents writing and running code in a sandbox [p64] — The leads were produced by the agent research campaigns described in Methods. (links L213 L214 L219)
  - made by M3 (method): VIA-align, agent-built structure aligner, run on 2.27 million structures [p69, p70] — The third campaign's 73,000 leads came from all-by-all VIA-align comparisons. (links L216 L217)
  - made by M6 (method): Lead flagging, rubric rating and time-course sampling of leads [p72, p74, p76] — The 331,000 promising leads were those flagged and scored by the ranking procedure. (links L212)
  - uses D1 (data): FLSHclust: 127,994 repeat-associated protein clusters [p67] — The second campaign explored the published FLSHclust clusters. (links L220)

### C3 (claim): Four conjectures verified experimentally, incl. nucleases and animal inteins [a4]
> We curated the most compelling as conjectures and verified four experimentally, including a new family of RNA-guided nucleases and self-splicing inteins in animal genomes.

- rests on E2 (evidence): Coral restriction-like nucleases and animal inteins tested in assays (Fig. 3) [p26, p27, p28, p29, p30] — The nuclease and intein verifications are the experimental results of Fig. 3. (links L195 L196 L197)
  - made by M4 (method): Identification and assays of coral nucleases and animal inteins [p91, p94, p95] — The candidates were found and tested by the coral nuclease and intein methods. (links L249 L251 L252 L253 L254)

### C4 (claim): Hundreds more conjectures shared, incl. a candidate 23rd amino acid [a5]
> We share hundreds more for the community to pursue, among them a candidate 23rd amino acid supported by genomic and proteomic evidence in existing public data.

- rests on E3 (evidence): Homocysteate mass at GAA-encoded positions in soil metaproteomes [p38, p39] — The 23rd amino acid candidate is supported by the metaproteomic mass evidence. (links L178 L199 L200)
  - made by M5 (method): Metaproteomic search for homocysteate [p105, p106] — The homocysteate masses come from the metaproteomic search described in Methods. (links L273 L274 L275 L276)

### C5 (claim): Discovery runs without humans and scales with team size and model [a6]
> Benchmarking shows that agentic discovery can proceed without human input and that its rate scales with team size and model capability, with efficiency rising about 50- fold across recent model generations.

- rests on E4 (evidence): Controlled 24-h runs: Model 7 gives most top-rated leads (Fig. 4) [p31, p32, p33, fig3] — Scaling with model and team size, and the 50-fold figure, come from the controlled runs. (links L183 L201 L202)
  - made by M2 (method): Controlled campaigns: six models, no human input, Model 7 grading [p97, p98, p99, p102] — The model comparison comes from the controlled campaigns and their grading. (links L258 L260)
- rests on E5 (evidence): Lead rate rose about 10-fold once Model 7 was used (Fig. 2) [p12, p14, fig2] — The rise in discovery with a more capable model is shown over the three-month time course. (links L203)
  - made by M2 (method): Controlled campaigns: six models, no human input, Model 7 grading [p97, p98, p99, p102] — The time-course ratings use the same Model 7 grading and model comparison. (links L223 L225)
  - made by M6 (method): Lead flagging, rubric rating and time-course sampling of leads [p72, p74, p76] — The before-and-after comparison weights a stratified sample of flagged leads. (links L222)

### C6 (claim): Agents are poised to become prolific contributors to biological discovery [a7]
> With data accumulating, computational power increasing, and models extracting more from datasets, agents are poised to become prolific contributors to biological discovery.

- discusses X1 (claim): Discussion: agents now use data faster than it accumulates [p55, p56] — The outlook is a projection drawn in the Discussion, not a tested result. (links L204 L206)
  - discusses E1 (evidence): About 2.3 million leads from three main campaigns (Fig. 1) [p7, p8, p9, p10, p11, fig1] — The Discussion interprets the scale of lead generation. (links L323)
    - made by M1 (method): Research campaigns: Claude agents writing and running code in a sandbox [p64] — The leads were produced by the agent research campaigns described in Methods. (links L213 L214 L219)
    - made by M3 (method): VIA-align, agent-built structure aligner, run on 2.27 million structures [p69, p70] — The third campaign's 73,000 leads came from all-by-all VIA-align comparisons. (links L216 L217)
    - made by M6 (method): Lead flagging, rubric rating and time-course sampling of leads [p72, p74, p76] — The 331,000 promising leads were those flagged and scored by the ranking procedure. (links L212)
    - uses D1 (data): FLSHclust: 127,994 repeat-associated protein clusters [p67] — The second campaign explored the published FLSHclust clusters. (links L220)
  - discusses E4 (evidence): Controlled 24-h runs: Model 7 gives most top-rated leads (Fig. 4) [p31, p32, p33, fig3] — The Discussion interprets the controlled scaling results. (links L324)
    - made by M2 (method): Controlled campaigns: six models, no human input, Model 7 grading [p97, p98, p99, p102] — The model comparison comes from the controlled campaigns and their grading. (links L258 L260)
  - discusses E5 (evidence): Lead rate rose about 10-fold once Model 7 was used (Fig. 2) [p12, p14, fig2] — The Discussion interprets the improvement across models. (links L326)
    - made by M2 (method): Controlled campaigns: six models, no human input, Model 7 grading [p97, p98, p99, p102] — The time-course ratings use the same Model 7 grading and model comparison. (links L223 L225)
    - made by M6 (method): Lead flagging, rubric rating and time-course sampling of leads [p72, p74, p76] — The before-and-after comparison weights a stratified sample of flagged leads. (links L222)

### X1 (claim): Discussion: agents now use data faster than it accumulates [p55, p56]
> Methodological advances have repeatedly transformed biology, but in recent years our ability to collect data has outstripped the capacity to fully utilize it. AI agents are reversing that trend, and they are able to prioritize and analyze extremely rich datasets. They are not limited to predefined analyses, as they can…
> The value of any hypothesis depends on its novelty, its impact, and the likelihood that it is true. Purely computational systems can increasingly establish the first two, but the third often depends on causative experimental validation. To that end, our verification of four examples demonstrates that agents can accurat…

- discusses E1 (evidence): About 2.3 million leads from three main campaigns (Fig. 1) [p7, p8, p9, p10, p11, fig1] — The Discussion interprets the scale of lead generation. (links L323)
  - made by M1 (method): Research campaigns: Claude agents writing and running code in a sandbox [p64] — The leads were produced by the agent research campaigns described in Methods. (links L213 L214 L219)
  - made by M3 (method): VIA-align, agent-built structure aligner, run on 2.27 million structures [p69, p70] — The third campaign's 73,000 leads came from all-by-all VIA-align comparisons. (links L216 L217)
  - made by M6 (method): Lead flagging, rubric rating and time-course sampling of leads [p72, p74, p76] — The 331,000 promising leads were those flagged and scored by the ranking procedure. (links L212)
  - uses D1 (data): FLSHclust: 127,994 repeat-associated protein clusters [p67] — The second campaign explored the published FLSHclust clusters. (links L220)
- discusses E4 (evidence): Controlled 24-h runs: Model 7 gives most top-rated leads (Fig. 4) [p31, p32, p33, fig3] — The Discussion interprets the controlled scaling results. (links L324)
  - made by M2 (method): Controlled campaigns: six models, no human input, Model 7 grading [p97, p98, p99, p102] — The model comparison comes from the controlled campaigns and their grading. (links L258 L260)
- discusses E5 (evidence): Lead rate rose about 10-fold once Model 7 was used (Fig. 2) [p12, p14, fig2] — The Discussion interprets the improvement across models. (links L326)
  - made by M2 (method): Controlled campaigns: six models, no human input, Model 7 grading [p97, p98, p99, p102] — The time-course ratings use the same Model 7 grading and model comparison. (links L223 L225)
  - made by M6 (method): Lead flagging, rubric rating and time-course sampling of leads [p72, p74, p76] — The before-and-after comparison weights a stratified sample of flagged leads. (links L222)

## Claims and the passages found as their evidence

Each sentence of the abstract, and the three passages the model placed closest to it (cosine; a suggestion, not a verdict).

### a1
> Public biological datasets are a valuable resource for discovery, but their growth has outpaced the expert judgment needed to interpret them.

1. p2 (paragraph, Introduction: Public biological datasets encompassing genomes, proteomes, and predicted structures are…), score 0.735
2. p58 (paragraph, Discussion: As high-quality hypotheses become abundant, curiosity and capacity to experimentally…), score 0.621
3. p55 (paragraph, Discussion: Methodological advances have repeatedly transformed biology, but in recent years…), score 0.618

### a2
> Here, we show that AI agents can exercise this judgment to uncover new biology at scale.

1. p5 (paragraph, Introduction: Here, we show that agents can exercise their judgment and…), score 0.744
2. p3 (paragraph, Introduction: Artificial intelligence (AI) agents could close this gap by flexibly…), score 0.738
3. p55 (paragraph, Discussion: Methodological advances have repeatedly transformed biology, but in recent years…), score 0.730

### a3
> Exploring genomes, transcriptomes, proteomes, and protein structures, Claude agents recorded millions of research leads.

1. p5 (paragraph, Introduction: Here, we show that agents can exercise their judgment and…), score 0.691
2. p11 (paragraph, Results: review. (b) Schematic of genome gazing, in which agents read…), score 0.657
3. p9 (paragraph, Results: Our three main campaigns explore data with different levels of…), score 0.655

### a4
> We curated the most compelling as conjectures and verified four experimentally, including a new family of RNA-guided nucleases and self-splicing inteins in animal genomes.

1. p27 (paragraph, Results: The second is inteins, protein segments that splice themselves out…), score 0.717
2. p28 (paragraph, Results: of genome-resident Polinton transposons[32,33] in at least ten animal phyla,…), score 0.714
3. p30 (paragraph, Results: (f)), score 0.694

### a5
> We share hundreds more for the community to pursue, among them a candidate 23rd amino acid supported by genomic and proteomic evidence in existing public data.

1. p5 (paragraph, Introduction: Here, we show that agents can exercise their judgment and…), score 0.700
2. p39 (paragraph, Results: To test this, agents turned to public soil metaproteomes from…), score 0.681
3. p38 (paragraph, Results: loads it onto the long tRNA, listing homocysteate as a…), score 0.679

### a6
> Benchmarking shows that agentic discovery can proceed without human input and that its rate scales with team size and model capability, with efficiency rising about 50- fold across recent model generations.

1. p32 (paragraph, Results: We found that model capability is a major driver of…), score 0.747
2. p31 (paragraph, Results: Human scientists helped guide many of the campaigns described so…), score 0.729
3. fig2 (Figure 2), score 0.722

### a7
> With data accumulating, computational power increasing, and models extracting more from datasets, agents are poised to become prolific contributors to biological discovery.

1. p55 (paragraph, Discussion: Methodological advances have repeatedly transformed biology, but in recent years…), score 0.729
2. p5 (paragraph, Introduction: Here, we show that agents can exercise their judgment and…), score 0.729
3. p56 (paragraph, Discussion: The value of any hypothesis depends on its novelty, its…), score 0.703

### a8
> ^*These authors contributed equally. ^†Correspondence: ekabrams@anthropic.com, mdurrant@anthropic.com, nicholasp@anthropic.com

1. p62 (paragraph, Author contributions: E.B.R., E.L.M., M.L.M., J.H., E.K.-A., M.G.D., N.T.P. Project administration: K.G.,…), score 0.615
2. p60 (paragraph, Author contributions: Conceptualization: P.H.Y., J.K., T.P., R.S.M., E.K.-A., M.G.D., N.T.P. Methodology and…), score 0.614
3. p1 (paragraph: Peter H. Yoon^, Jonah Kallenbach^, Tianyi Peng^, Raul S. Molina^,…), score 0.598

## Topics, in the order the paper reaches them

- **T1** (21 units): discovery, datasets, biological, exploring genomes, agents, biology. Sections: Introduction (8); Discussion (7); Abstract (6).
  > Public biological datasets are a valuable resource for discovery, but their growth has outpaced the expert judgment needed to interpret them. Here, we show that AI agents can exercise this judgment to uncover new biology at scale. Exploring…
- **T2** (32 units): claude, conjectures, campaigns, agents, fully autonomous, mgdb. Sections: Results (10); Materials and Methods (10); Author contributions (5); Discussion (4).
  > Agents were not isolated from each other, and leads were often derived from cross- campaign collaborations (Supplementary Fig. 2k). Agents filtered the leads based on the strength of the supporting evidence and potential impact, and posted …
- **T3** (43 units): catalytic, proteins, inteins, coral, genomes, c-to-t changes. Sections: Results (18); Materials and Methods (12); Supplementary Information (11); Introduction (1).
  > Coral nucleases. (a) Nuclease loci in coral genomes, to scale, with nuclease domains widened. White, partial or altered copies. (b) Eco29kI and the tested coral proteins, aligned at the first catalytic residue. Ticks, catalytic residues; go…
- **T4** (26 units): chains, pairs, dali, domains, via-align, structures. Sections: Supplementary Note 1. Description of VIA-align (14); Materials and Methods (9); Supplementary Information (2); Results (1).
  > Design and benchmarks of VIA-align. (a) Schematic of VIA-align, which uses the scoring formula of DALI[66] but does not run DaliLite. (b) Comparison of structure alignment programs. (c-d) Shared domains found in two held-out sets (c) and in…
- **T5** (38 units): leads, conjectures, rated, bioinformatic tool development, extra-high reasoning effort, accumulated faster. Sections: Results (16); Materials and Methods (13); Supplementary Information (5); Discussion (4).
  > As we deployed more agents and more capable models, leads accumulated faster, and their evidence and predictions became ever more compelling. As an example, all of the six untested conjectures we highlight in this study were developed after…
- **T6** (25 units): dna, cleavage, fridge, orthologs, schematic, guides. Sections: Materials and Methods (13); Results (10); Supplementary Information (2).
  > To test this, we assayed 24 diverse FRIDGE orthologs, each with one repeat of its array, in a cell-free system (Fig. 3d). Four of these proteins cut both strands of DNA at their predicted target sites but did not cut non-target DNA (Fig. 3e…
- **T7** (12 units): top-rated leads, rose roughly exponentially, teams produced top-rated, grades, model capability, token rose roughly. Sections: Results (5); Supplementary Information (4); Materials and Methods (3).
  > With 30 agents, Model 7 produced the most leads (Fig. 4b), and its margin was even larger for top-rated leads (Fig. 4c), where it led in all three datasets (Fig. 4d-f) and at every team size (Supplementary Fig. 7a-b). Notably, top-rated lea…
- **T8** (13 units): gaa, codon, unmodified peptides, soil, glutamate, homocysteate. Sections: Materials and Methods (7); Results (4); Supplementary Information (2).
  > The homocysteate mass, first seen in an exploratory search, was specified as a modification of glutamate (+35.967 Da). Most searches allowed it only at GAA and included control masses and decoys; unmodified peptides were filtered at a 1% fa…
- **T9** (17 units): rna reads across, exons, guide rnas, guides, partly assembled, essential mitochondrial gene. Sections: Results (10); Materials and Methods (7).
  > Joined by their overlaps, they spell more than 500 codons of the essential mitochondrial gene cox1 (Supplementary Fig. 9e). In samples from several relatives, we also found partly assembled transcripts that begin where guides do, capturing …
- **T10** (10 units): olfactory, gpr, shark, receptor families, genes, nose. Sections: Results (6); Materials and Methods (4).
  > This family usually has hundreds to thousands of intact genes in sharks, rays, and chimaeras, and agents hypothesized they may be directly involved in olfaction (Fig. 5d; Supplementary Fig. 10a). Accordingly, agents observed in RNA-seq data…
- **T11** (10 units): strains, rings, circular dnas, alternative mobilization mechanism, agent swarms occur, positive libraries deposited. Sections: Materials and Methods (6); Results (4).
  > Agents exploring short-read sequencing of mold genomes discovered hundreds of similar-length circular DNAs. This collection of DNAs, most encoding one gene, includes 15 of 19 giant virus core genes needed for transcription and DNA replicati…
- **T12** (25 units): opus, maximum reasoning effort, loci, worked offline, mythos, gene finder trained. Sections: Materials and Methods (24); Supplementary Information (1).
  > Seven models, including Opus 4.6, were asked to report the features and likely function of the loci. They worked offline at maximum reasoning effort with Pfam, Swiss-Prot, and programs including HMMER, BLAST+, and Foldseek. Each model made …

The paper's path through them (a run of units in one topic shown once, with its length):

T1×6 > T2 > T1×5 > T2 > T1×3 > T3 > T2×7 > T4 > T2×2 > T5×9 > T3×4 > T6×4 > T3×6 > T6×4 > T2 > T7×4 > T5×5 > T7 > T5 > T8 > T3×2 > T8×2 > T3 > T9×9 > T10×6 > T3×2 > T6×2 > T3×2 > T11×4 > T5 > T8 > T9 > T3 > T1×7 > T5×4 > T2×4 > T3 > T2×10 > T5×6 > T2 > T3 > T4×9 > T2×3 > T5 > T2×2 > T5×3 > T12×13 > T6×7 > T3×2 > T9 > T6 > T3×4 > T6 > T12×4 > T5×2 > T7×3 > T12×7 > T5 > T8×7 > T3 > T9×3 > T3 > T9×3 > T10×4 > T3 > T6 > T3 > T6×3 > T11×6 > T3 > T12 > T3×3 > T5×2 > T4×2 > T6×2 > T3×5 > T7×4 > T5×3 > T8×2 > T3×3 > T4×14

## Open questions

Stated by the paper (a sentence saying something is not known, or that its authors could not do; found by its phrase):

- Q1 (p19, Results; “has remained unknown”): The ebg operon encodes a two-component beta-galactosidase (EbgA and EbgC) whose natural substrate has remained unknown for over 50 years[17,18] (Fig. 3a).
- Q2 (p41, Results; “remain to be determined”): Which enzymes copy the guides into the mRNA, how the correct order is ensured, and why this lineage abandoned ordinary genes remain to be determined.
- Q3 (p50, Results; “is unclear”): The replication and inheritance mechanism is unclear, but the maintenance of transcription machinery and the similar size of rings within a sample despite variable gene length (Fig. 5f) suggests the ring swarm is a mobile genetic element distributed across many molecules that are maintained and inherited together.

## Findings to look at

- F1 figure-missing (p19): Figure 3 is cited, but no caption for it was found
- F2 figure-missing (p37): Figure 9 is cited, but no caption for it was found
- F3 figure-missing (p48): Figure 10 is cited, but no caption for it was found
- F4 citation-no-entry (p47): the callout [57,58] (57) has no entry in the reference list
- F5 citation-no-entry (p47): the callout [57,58] (58) has no entry in the reference list
- F6 citation-no-entry (p47): the callout [59] (59) has no entry in the reference list
- F7 citation-no-entry (p50): the callout [60] (60) has no entry in the reference list
- F8 citation-no-entry (p50): the callout [61–64] (61) has no entry in the reference list
- F9 citation-no-entry (p50): the callout [61–64] (62) has no entry in the reference list
- F10 citation-no-entry (p50): the callout [61–64] (63) has no entry in the reference list
- F11 citation-no-entry (p50): the callout [61–64] (64) has no entry in the reference list
- F12 citation-no-entry (p59): the callout (supported by the French National Research Agency under France 2030, ANR-22-EXAT-0001 to 0004) (france:2030) has no entry in the reference list
- F13 citation-no-entry (p64): the callout [12,65] (65) has no entry in the reference list
- F14 citation-no-entry (p69): the callout [66] (66) has no entry in the reference list
- F15 citation-no-entry (p70): the callout [68] (68) has no entry in the reference list
- F16 citation-no-entry (p70): the callout [69] (69) has no entry in the reference list
- F17 citation-no-entry (p70): the callout [70] (70) has no entry in the reference list
- F18 citation-no-entry (p70): the callout [71] (71) has no entry in the reference list
- F19 citation-no-entry (p70): the callout [73] (73) has no entry in the reference list
- F20 citation-no-entry (p70): the callout [74] (74) has no entry in the reference list
- F21 citation-no-entry (p70): the callout [75] (75) has no entry in the reference list
- F22 citation-no-entry (p71): the callout [77] (77) has no entry in the reference list
- F23 citation-no-entry (p71): the callout [69] (69) has no entry in the reference list
- F24 citation-no-entry (p78): the callout [78] (78) has no entry in the reference list
- F25 citation-no-entry (p78): the callout [79] (79) has no entry in the reference list
- F26 citation-no-entry (p78): the callout [80] (80) has no entry in the reference list
- F27 citation-no-entry (p78): the callout [81] (81) has no entry in the reference list
- F28 citation-no-entry (p91): the callout [76] (76) has no entry in the reference list
- F29 citation-no-entry (p102): the callout [82] (82) has no entry in the reference list
- F30 citation-no-entry (p108): the callout (CCAP 1982/1) (ccap:1982) has no entry in the reference list
- F31 citation-no-entry (p117): the callout [59] (59) has no entry in the reference list
- F32 citation-no-entry (p120): the callout [60] (60) has no entry in the reference list
- F33 citation-no-entry (fig7): the callout [66] (66) has no entry in the reference list
- F34 citation-no-entry (p128): the callout [70] (70) has no entry in the reference list
- F35 citation-no-entry (p128): the callout [66,67] (66) has no entry in the reference list
- F36 citation-no-entry (p128): the callout [66,67] (67) has no entry in the reference list
- F37 citation-no-entry (p128): the callout [69] (69) has no entry in the reference list
- F38 entry-not-cited (ref42): reference 42 is never cited: (68) L. Reifenrath et al., LoL-align: sensitive and fast probabilistic protein structure a
- F39 entry-not-cited (ref43): reference 43 is never cited: (69) M. van Kempen et al., Fast and accurate protein structure search with Foldseek. Natur
- F40 entry-not-cited (ref54): reference 54 is never cited: (80) F. Holst et al., Helixer: ab initio prediction of primary eukaryotic gene models comb
