<html><head></head><body><h1>Calculation Logic</h1>
<p>When an inspection is created (<code>POST /history</code>), the backend classifies every grain into <strong>Composition</strong> (by length) and <strong>Defects</strong> (by type). All logic is in <code>inspectionService.ts</code>.</p>
<hr>
<h2>How It Works</h2>
<pre><code class="language-mermaid">flowchart LR
    A[Each grain] --&gt; B{Match subStandard&lt;br/&gt;by shape + length}
    B -- match --&gt; C[Add weight to&lt;br/&gt;composition bucket]
    B -- no match --&gt; D[Skip]
    A --&gt; E{Type ≠ white?}
    E -- yes --&gt; F[Add weight to&lt;br/&gt;defect bucket]
    E -- no --&gt; G[White = not a defect]
</code></pre>
<ol>
<li><strong>For each grain</strong>, find the subStandard where <code>grain.shape ∈ subStandard.shape</code> AND length is in range</li>
<li>Accumulate weight per subStandard → <strong>Composition</strong></li>
<li>Accumulate weight per grain type (excluding white) → <strong>Defects</strong></li>
<li>Convert to percentages: <code>(bucketWeight / totalWeight) × 100</code>, round to 2 decimals</li>
</ol>
<hr>
<h2>Standards</h2>
<p>Each standard defines length ranges. Example — <strong>Standard Class 1:</strong></p>

Category | Condition | Length Range
-- | -- | --
ข้าวเต็มเมล็ด (whole grain) | > 7 AND < 99 | Long grains
ข้าวหักใหญ่ (large broken) | > 3.5 AND < 7 | Medium grains
ข้าวหักทั่วไป (general broken) | > 0 AND < 3.5 | Short grains


<hr>
<h2>Edge Cases</h2>
<ul>
<li><strong>Unmatched grains:</strong> Skipped from composition, but weight still counts in <code>totalWeight</code> (prevents percentage inflation)</li>
<li><strong>White grains:</strong> Classified in composition but never appear in the defect table</li>
<li><strong>Defect table:</strong> Always shows 6 types (yellow, paddy, damaged, glutinous, chalky, red) + total row, even if 0%</li>
</ul></body></html>