<!DOCTYPE html>

<html lang="en" data-content_root="./">
<body>

            
  <section id="module-feldcous">
<span id="feldcous-module"></span><h1>feldcous module</h1>
<p>Stats functions for use in analysis of faint signals in the low-count regime</p>
<dl class="simple">
<dt>Dependencies:</dt><dd><p>numpy 1.17.3
scipy 1.3.1</p>
</dd>
</dl>
<p>Sophia Flury 2021.02.20</p>

<h3>calc_conf</h3>
<dl class="py function">
<dt class="sig sig-object py" id="feldcous.calc_conf">
<span class="sig-prename descclassname"><span class="pre">feldcous.</span></span><span class="sig-name descname"><span class="pre">calc_conf</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">gross</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">bkg</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">p_conf</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">p_det</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">0.1587</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>calc_conf</p>
</dd>
<dt>Purpose:</dt><dd><p>Calculate the confidence intervals on a Poisson source with background
using Feldman &amp; Cousins if gross &gt; background, bootstrapping if gross &lt;
background, or sqrt(gross+background) if source gross &gt; 256.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">gross (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>gross measured counts</p>
</dd>
<dt class="field-even">bkg (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>estiamted background counts</p>
</dd>
<dt class="field-odd">p_conf (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>probability intervals of the desired confidence intervals
(e.g., 0.68 for 1-sigma confidence interval)</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">p_det (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>threshold probability for detection. Default is 0.1587.</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">conf_lower (<em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>lower confidences on source counts</p>
</dd>
<dt class="field-even">conf_upper (<em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>upper confidences on source counts</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>calc_det_prob</h3>
<dl class="py function">
<dt class="sig sig-object py" id="feldcous.calc_det_prob">
<span class="sig-prename descclassname"><span class="pre">feldcous.</span></span><span class="sig-name descname"><span class="pre">calc_det_prob</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">sig</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">bkg</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>calc_det_prob</p>
</dd>
<dt>Purpose:</dt><dd><p>Calculate the probability that measured counts were sampled from the
distribution of background counts.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">sig (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>gross signal counts</p>
</dd>
<dt class="field-even">bkg (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>background counts</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">p_nb (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>probability that the signal is sampled from
the background</p>
</dd>
<dt class="field-even">signif (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>normal significance corresponding to P(&gt;N|B)
assuming a normal distribution</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>calc_source</h3>
<dl class="py function">
<dt class="sig sig-object py" id="feldcous.calc_source">
<span class="sig-prename descclassname"><span class="pre">feldcous.</span></span><span class="sig-name descname"><span class="pre">calc_source</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">gross</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">bkg</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">p_det</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">0.1587</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">sigma</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">1.0</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>calc_source</p>
</dd>
<dt>Purpose:</dt><dd><p>calculate the confidence intervals on a Poisson source with background
using Feldman &amp; Cousins if gross &gt; background, bootstrapping if gross &lt;
background, or sqrt(gross+background) if source gross-background &gt; 100.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">gross (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>gross measured counts</p>
</dd>
<dt class="field-even">bkg (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>estiamted background counts</p>
</dd>
<dt class="field-odd">bkg_err (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>uncertainty in background counts</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">p_det (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>threshold probability for detection. Default is 0.1587.</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">src (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>source counts</p>
</dd>
<dt class="field-even">src_lower (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>15.87th percentile error on source counts</p>
</dd>
<dt class="field-odd">src_upper (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>84.13th percentile error on source counts</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>cumtrapz</h3>
<dl class="py function">
<dt class="sig sig-object py" id="feldcous.cumtrapz">
<span class="sig-prename descclassname"><span class="pre">feldcous.</span></span><span class="sig-name descname"><span class="pre">cumtrapz</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">x</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">y</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">norm</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">True</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>cumtrapz</p>
</dd>
<dt>Purpose:</dt><dd><p>Compute the cumulative integral of a given integrand using trapezoid rule.
Optionally normalizes so that the integral goes to 1 over the range of x.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">x (<em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>integrand abscissa</p>
</dd>
<dt class="field-even">y (<em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>integrand ordinate</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">norm (<em>bool</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Optional normalization so that total integral over x is 1.</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">cumint (<em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>cumulative integral at each value of x</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>feldman_cousins</h3>
<dl class="py function">
<dt class="sig sig-object py" id="feldcous.feldman_cousins">
<span class="sig-prename descclassname"><span class="pre">feldcous.</span></span><span class="sig-name descname"><span class="pre">feldman_cousins</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">gross</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">bkg</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">p_conf</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">delta_mu</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">0.01</span></span></em><span class="sig-paren">)</span></dt>
<dd><blockquote>
<div><dl class="simple">
<dt>Name:</dt><dd><p>feldman_cousins</p>
</dd>
</dl>
</div></blockquote>
<dl class="simple">
<dt>Purpose:</dt><dd><p>Compute Neyman-Pearson confidence intervals following Feldman &amp; Cousins
1998, Phys.Rev.D.,57,3873, as originally implemented by Worseck et al 2016,
ApJ 825, 144, and Makan et al 2020, in C.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">gross (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>measured gross counts</p>
</dd>
<dt class="field-even">bkg (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>measured/model background counts</p>
</dd>
<dt class="field-odd">p_conf (<em>float</em>, <em>list</em>, or <em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>probability confidence
interval(s) to evaluate mu</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">delta_mu (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>resolution in the simulated measurements mu. Small
values will improve contraints but require much more
computation time. Lower limit of 1e-4 and upper
limit of sqrt(gross) are imposed for speed and
sufficient sampling. Default is delta_mu = 0.01</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">conf_lower (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>1xN array of lower confidence intervals where
N is the number of provided confidence values</p>
</dd>
<dt class="field-even">conf_upper (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>1xN array of upper confidence intervals where
N is the number of provided confidence values</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>invtrans_interp</h3>
<dl class="py function">
<dt class="sig sig-object py" id="feldcous.invtrans_interp">
<span class="sig-prename descclassname"><span class="pre">feldcous.</span></span><span class="sig-name descname"><span class="pre">invtrans_interp</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">x</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">ll</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">n_samp</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">100000</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>inv_trans_interp</p>
</dd>
<dt>Purpose:</dt><dd><p>Use inverse transform method to sample deviates from a log likelihood
function given only a set of nodes defining the log likelihood. CDF is
calculated using trapezoid rule. Variable x is interpolated with respect to
the CDF to translate uniform deviates into the desired distribution.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">x (<em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>nodes of variable x at which the log likelihood is known</p>
</dd>
<dt class="field-even">ll (<em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>log likelihood nodes of values x</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">n_samp (<em>int</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>number of deviates to sample from the interpolated log
likelihood distribution</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">samples (<em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>samples of log likelihood</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>poiss_conf_lim</h3>
<dl class="py function">
<dt class="sig sig-object py" id="feldcous.poiss_conf_lim">
<span class="sig-prename descclassname"><span class="pre">feldcous.</span></span><span class="sig-name descname"><span class="pre">poiss_conf_lim</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">mu</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">p_conf</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>poiss_conf_lim</p>
</dd>
<dt>Purpose:</dt><dd><p>Compute confidence limits on a measured/known background for given quantiles
assuming the background is the mean of a Poisson distribution.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">mu (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>known/measured counts</p>
</dd>
<dt class="field-even">p_conf (<em>float</em> or <em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>probability intervals of the desired
confidence intervals</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">conf_lower (<em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>lower confidence intervals</p>
</dd>
<dt class="field-even">conf_upper (<em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>upper confidence intervals</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>poisson_pmf</h3>
<dl class="py function">
<dt class="sig sig-object py" id="feldcous.poisson_pmf">
<span class="sig-prename descclassname"><span class="pre">feldcous.</span></span><span class="sig-name descname"><span class="pre">poisson_pmf</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">n</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">mu</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>poisson_pmf</p>
</dd>
<dt>Purpose:</dt><dd><p>Compute the Poisson probability of getting counts n given some mean mu.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">n (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>number of counts</p>
</dd>
<dt class="field-even">mu (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>mean counts of distribution</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">cdf (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Poisson probability mass function at n</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>sample_source</h3>
<dl class="py function">
<dt class="sig sig-object py" id="feldcous.sample_source">
<span class="sig-prename descclassname"><span class="pre">feldcous.</span></span><span class="sig-name descname"><span class="pre">sample_source</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">gross</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">bkg</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">p_conf</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">n_samp</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">100000</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">p_det</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">0.1587</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>sample_source</p>
</dd>
<dt>Purpose:</dt><dd><p>Sample variates from the likelihood distribution of a measured signal given
the gross signal and the background. Determines confidence intervals of
the source signal given the gross signal, background, and a range of
probabilities for the desired confidence ratios. Builds log likelihood
distribution from the confidence intervals and probabilities and samples
this likelihood distribution a given number of times.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">gross (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>gross signal</p>
</dd>
<dt class="field-even">bkg (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>background noise in signal</p>
</dd>
<dt class="field-odd">p_conf (<em>float</em> or <em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>probability intervals of the desired
confidence intervals</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">n_samp (<em>int</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>number of samples to draw from the likelihood distribution</p>
</dd>
<dt class="field-even">p_det (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>threshold probability for detection. Default is 0.1587.</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">samples (<em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>1xn_samp array of samples of the likelihood
distribution for source = gross - background</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>skellam_cdf</h3>
<dl class="py function">
<dt class="sig sig-object py" id="feldcous.skellam_cdf">
<span class="sig-prename descclassname"><span class="pre">feldcous.</span></span><span class="sig-name descname"><span class="pre">skellam_cdf</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">n</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">mu1</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">mu2</span></span></em><span class="sig-paren">)</span></dt>
<dd></dd></dl>

<h3>skellam_conf_lim</h3>
<dl class="py function">
<dt class="sig sig-object py" id="feldcous.skellam_conf_lim">
<span class="sig-prename descclassname"><span class="pre">feldcous.</span></span><span class="sig-name descname"><span class="pre">skellam_conf_lim</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">mu1</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">mu2</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">p_conf</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>skellam_conf_lim</p>
</dd>
<dt>Purpose:</dt><dd><p>Compute confidence limits on a measured/known difference of Poisson variates
for given quantiles assuming.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">mu1 (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>known/measured counts 1 (gross signal)</p>
</dd>
<dt class="field-even">mu1 (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>known/measured counts 2 (background)</p>
</dd>
<dt class="field-odd">p_conf (<em>float</em> or <em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>probability intervals of the desired
confidence intervals</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">conf_lower (<em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>lower confidence intervals</p>
</dd>
<dt class="field-even">conf_upper (<em>ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>upper confidence intervals</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<h3>skellam_pmf</h3>
<dl class="py function">
<dt class="sig sig-object py" id="feldcous.skellam_pmf">
<span class="sig-prename descclassname"><span class="pre">feldcous.</span></span><span class="sig-name descname"><span class="pre">skellam_pmf</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">n</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">mu1</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">mu2</span></span></em><span class="sig-paren">)</span></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>skellam_pmf</p>
</dd>
<dt>Purpose:</dt><dd><p>Compute the Skellam probability of getting some difference n between counts
given means mu1 and mu2 for two Poisson distributions.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">n (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>number of counts</p>
</dd>
<dt class="field-even">mu1 (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>mean counts of distribution 1</p>
</dd>
<dt class="field-odd">mu2 (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>mean counts of distribution 3</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">pmf (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>Skellam probability mass function n ~ mu1 - mu2</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

</section>

  </body>
</html>