<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h1><strong>Mathematical Foundations of the Random Walk Simulation 📈🎲</strong></h1>
<p>This page explains the mathematical ideas behind the Random Walk Simulation used in this project. The goal is to show how simple assumptions about returns lead to realistic‑looking price paths.</p>
<hr>
<h2><strong>1. What Is a Random Walk?</strong></h2>
<p>A <strong>random walk</strong> is a process where each step is determined by a random shock.<br>
In finance, we apply this idea to <strong>returns</strong>, not prices.</p>
<p>At each time step <em>t</em>, the return is drawn from a normal distribution:</p>
<p><strong>rₜ ~ Normal(μ, σ²)</strong></p>
<p>Where:</p>
<ul>
<li><strong>μ</strong> = average return (drift)</li>
<li><strong>σ</strong> = volatility</li>
<li>Returns are <strong>i.i.d.</strong> (independent and identically distributed)</li>
</ul>
<p>This is the simplest possible model for asset returns.</p>
<hr>
<h2><strong>2. From Returns to Prices</strong></h2>
<p>Prices evolve by compounding returns.</p>
<p>If <strong>Sₜ</strong> is the price at time <em>t</em>, then:</p>
<p><strong>Sₜ = Sₜ₋₁ × exp(rₜ)</strong></p>
<p>Starting from an initial price <strong>S₀</strong>, the price after <em>t</em> steps is:</p>
<p><strong>Sₜ = S₀ × exp(r₁ + r₂ + ... + rₜ)</strong></p>
<p>This means:</p>
<ul>
<li>returns <strong>add up</strong></li>
<li>prices <strong>multiply</strong></li>
</ul>
<p>This is why we simulate <strong>returns first</strong>, then convert them to <strong>prices</strong>.</p>
<hr>
<h2><strong>3. Why Use Log Returns?</strong></h2>
<p>Using log returns has two major advantages:</p>
<h3>✔ Prices stay positive</h3>
<p>Because the exponential function is always positive.</p>
<h3>✔ Log returns add up cleanly</h3>
<p>The log of the price evolves as:</p>
<p><strong>log(Sₜ) = log(S₀) + (r₁ + r₂ + ... + rₜ)</strong></p>
<p>This makes the math stable and easy to work with.</p>
<hr>
<h2><strong>4. Distribution of Returns</strong></h2>
<p>Since each return is drawn from a normal distribution:</p>
<p><strong>rₜ ~ Normal(μ, σ²)</strong></p>
<p>The histogram of returns should look roughly bell‑shaped, and the KDE curve approximates a Gaussian density.</p>
<p>This is exactly what the <strong>return distribution plot</strong> visualizes.</p>
<hr>
<h2><strong>5. What Does the Price Path Look Like?</strong></h2>
<p>Even though returns are normally distributed, the <strong>price path is not</strong>.</p>
<p>Because prices are exponential of cumulative returns:</p>
<p><strong>Sₜ = S₀ × exp(sum of returns)</strong></p>
<p>This produces:</p>
<ul>
<li>upward drift if <strong>μ &gt; 0</strong></li>
<li>downward drift if <strong>μ &lt; 0</strong></li>
<li>volatility proportional to <strong>σ</strong></li>
<li>realistic‑looking fluctuations</li>
</ul>
<p>This is the foundation of many financial models, including <strong>Geometric Brownian Motion (GBM)</strong>.</p>
<hr>
<h2><strong>6. Why This Model Matters</strong></h2>
<p>This simple random walk captures several key ideas in quantitative finance:</p>
<ul>
<li>randomness in returns</li>
<li>compounding effects</li>
<li>volatility‑driven price movement</li>
<li>distributional behavior of returns</li>
</ul>
<p>It’s a perfect starting point before exploring more advanced models like:</p>
<ul>
<li>GBM</li>
<li>Ornstein–Uhlenbeck</li>
<li>Jump Diffusion</li>
<li>Stochastic Volatility (Heston)</li>
</ul>
<hr>
<h2><strong>7. Summary Table</strong></h2>

Concept | Meaning
-- | --
Returns | Random shocks drawn from a normal distribution
Prices | Exponential of cumulative returns
Random Walk | Sum of independent random steps
Output | Realistic‑looking synthetic price paths


<hr>
</body></html><!--EndFragment-->
</body>
</html>