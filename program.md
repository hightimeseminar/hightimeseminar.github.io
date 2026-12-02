---
layout: page
title:
permalink: /program/
---

<!-- Page title banner -->
{% include hero.html title="Programme" image="/assets/img/htd-hero5.png" position="center 10%" %}


<style>

/* =========================================================
   PROGRAMME PAGE
   ========================================================= */

  

/* =========================================================
   TALK CARDS
   ========================================================= */

.talk-card {
  background: #f7f7f7;
  border: 1px solid #dddddd;
  border-radius: 18px;

  padding: 24px 28px;

  margin-top: 25px;
  margin-bottom: 50px;

  box-shadow: 0 2px 6px rgba(0,0,0,0.04);
}


/* Date */
.talk-date {
  display: inline-block;

  background-color: #bb446c;
  color: white;

  font-family: monospace;
  font-size: 1.05em;
  font-weight: bold;
  letter-spacing: 0.04em;

  padding: 7px 13px;
  margin-bottom: 18px;

  border-radius: 6px;
}


/* Talk title */
.talk-title {
  margin: 4px 0 13px 0;

  font-size: 1.45em;
  line-height: 1.3;

  color: #292929;
}


/* Speaker */
.talk-speaker {
  font-size: 1.05em;
  color: #404040;

  margin-bottom: 18px;
}


/* Affiliation */
.talk-affiliation {
  margin-left: 7px;
  color: #666666;
}

.talk-affiliation::before {
  content: "— ";
}


/* Abstract */
.talk-abstract {
  border-top: 1px solid #dddddd;

  padding-top: 16px;

  line-height: 1.65;
  color: #444444;
}


/* Placeholder entries */
.talk-placeholder .talk-title {
  color: #666666;
  font-style: italic;
}

.talk-placeholder .talk-speaker {
  color: #777777;
}


/* =========================================================
   MOBILE
   ========================================================= */

@media (max-width: 768px) {

  .talk-card {
    padding: 20px;
    margin-bottom: 38px;
  }

  .talk-title {
    font-size: 1.3em;
  }

  .talk-affiliation {
    display: block;
    margin-left: 0;
    margin-top: 3px;
  }

  .talk-affiliation::before {
    content: "";
  }
}

   /* =========================================================
   TIMEZONE CONVERTER
   ========================================================= */

.time-converter {
  margin-top: 22px;
  padding: 16px 20px;

  border: 1px solid #dddddd;
  border-radius: 12px;

  background: #f7f7f7;

  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
}

.time-converter-text {
  line-height: 1.4;
}

.time-converter-text strong {
  color: #333333;
}

.time-converter-text span {
  color: #666666;
  font-size: 0.92em;
}

#timezone-select {
  min-width: 260px;

  padding: 9px 12px;

  border: 1px solid #cccccc;
  border-radius: 8px;

  background: white;
  color: #333333;

  font-size: 0.95em;
}


/* UTC + converted local time */

.talk-time {
  margin-top: -8px;
  margin-bottom: 18px;

  font-size: 0.95em;
}

.talk-utc {
  color: #666666;
  font-weight: bold;
}

.talk-local-time {
  margin-left: 10px;
  color: #276b77;
  font-weight: bold;
}

.talk-local-time::before {
  content: "→ ";
}


@media (max-width: 768px) {

  .time-converter {
    flex-direction: column;
    align-items: stretch;
  }

  #timezone-select {
    width: 100%;
    min-width: 0;
  }

  .talk-local-time {
    display: block;
    margin-left: 0;
    margin-top: 4px;
  }

  .talk-local-time::before {
    content: "Your time: ";
  }
}

</style>



<!-- =======================================================
     INTRODUCTION
     ======================================================= -->

<div class="programme-intro">

  <p>
    Talks are held on <strong>Tuesdays at 12:00 with summer time and 13:00 UTC after the 25 of October</strong> via Zoom.
    Your local time is shown automatically for each individual seminar.
    Each seminar consists of a <strong>50-minute presentation followed by Q&amp;A</strong>.
    The first three seminars will take place weekly, followed by a fortnightly schedule.
  </p>

  <div class="time-converter">
    <div class="time-converter-text">
      <strong>Show talks in your local time</strong><br>
      <span>
        Your timezone is detected automatically, or you can choose another one.
      </span>
    </div>

    <select id="timezone-select" aria-label="Choose timezone"></select>
  </div>

</div>

<h2>Upcoming talks</h2>


<!-- =======================================================
     6 OCTOBER
     ======================================================= -->
<!--
<div class="talk-card">

  <div class="talk-date">
    6 October 2026
  </div>

  <div class="talk-time">
  <span class="talk-utc">12:00 UTC</span>
  <span
    class="talk-local-time"
    data-utc="2026-10-06T12:00:00Z">
  </span>
</div>

  <h3 class="talk-title">
    Higher Time Derivatives: the Good, the Bad and the Ugly
  </h3>

  <div class="talk-speaker">
    <strong>Richard Woodard</strong>
    <span class="talk-affiliation">University of Florida</span>
  </div>

  <div class="talk-abstract">
    <strong>Abstract.</strong>
    Aside from philosophical interest, Lagrangians that contain higher time
    derivatives hold great interest for quantum gravity owing to the theorem
    of the late Kelly Stelle that adding fundamental Ricci-squared and
    Weyl-squared terms to the Hilbert action would result in a perturbatively
    renormalizable theory. The reason we still have a ``problem of quantum
    gravity'' is that the Weyl-squared term is not allowed. I explain why not,
    and hopefully debunk some of the confused and confusing literature on
    this subject. This talk is based on astro-ph/0601672, arXiv:1506.022,
    arXiv:2306.09596 and arXiv:2602.16190.
  </div>

</div>
-->


<!-- =======================================================
     13 OCTOBER
     ======================================================= -->

<!-- <div class="talk-card talk-placeholder">

  <div class="talk-date">
    13 October 2026
  </div>

  <div class="talk-time">
  <span class="talk-utc">12:00 UTC</span>
  <span
    class="talk-local-time"
    data-utc="2026-10-13T12:00:00Z">
  </span>
</div>

  <h3 class="talk-title">
    Stable Quantum Ghost
  </h3>

  <div class="talk-speaker">
    <strong>Alexander Vikman</strong>
    <span class="talk-affiliation">FZU - Institute of Physics of the Czech Academy of Sciences</span>
  </div>

 <div class="talk-abstract">
    <strong>Abstract.</strong>
    I will discuss results of our recent work e-Print: 2604.21823
    [hep-th]. There we quantized a system consisting of a harmonic
   oscillator polynomially coupled to a ghost with negative kinetic
energy. Such systems often arise from reformulating the Ostrogradski
Hamiltonian of higher-derivative theories. In our previous work JCAP
11 (2023) 031, e-Print: 2305.09631 [gr-qc], we demonstrated that the
interactions in this system are such that the motion is globally
stable for all initial data. We proved that, owing to an integral of
motion with a positive discrete spectrum, the following hold: i) the
Hamiltonian has a pure point spectrum unbounded in both directions,
ii) the evolution is manifestly unitary, iii) the vacuum is well
defined, and iv) expectation values for the squares of canonical
variables are all bounded. Numerical solutions of the Schrödinger
equation confirmed these results. We argued that the discrete spectrum
of the integral of motion enforces stability for extended
interactions.
  </div>
</div> -->



<!-- =======================================================
     20 OCTOBER
     ======================================================= -->

<!--<div class="talk-card talk-placeholder">

  <div class="talk-date">
    20 October 2026
  </div>

  <div class="talk-time">
  <span class="talk-utc">12:00 UTC</span>
  <span
    class="talk-local-time"
    data-utc="2026-10-20T12:00:00Z">
  </span>
</div>

  <h3 class="talk-title">
    Understanding Classical Stability
  </h3>

  <div class="talk-speaker">
    <strong>Jordi Gaset Rifà</strong>
    <span class="talk-affiliation">CUNEF Universidad</span>
  </div>

 <div class="talk-abstract">
    <strong>Abstract.</strong>
  The main classical obstruction to the physical viability of higher-order field theories is their potential instability. In this talk, we will elucidate what stability of classical systems means and how to analytically (dis)prove it. We will start by defining and classifying the different notions of stability and their relation to other problems in physics and mathematics. Then, we will explain the existing analytical methods to prove stability, including the most general one based on confining functions. We will end with a discussion on the limits of current analytical methods, and the relevance of integrability in this context.
  </div>


</div>-->



<!-- =======================================================
     3 NOVEMBER
     ======================================================= -->

<!-- <div class="talk-card talk-placeholder">

  <div class="talk-date">
    3 November 2026
  </div>

  <div class="talk-time">
  <span class="talk-utc">13:00 UTC</span>
  <span
    class="talk-local-time"
    data-utc="2026-11-03T13:00:00Z">
  </span>
</div>

  <h3 class="talk-title">
    Emergent Time, a Scalar-Tensor Extension of Quadratic Gravity, and a Possible Resolution of the Ghost Problem
  </h3>

  <div class="talk-speaker">
    <strong>Shinji Mukohyama</strong>
    <span class="talk-affiliation">RESCEU, University of Tokyo & YITP, Kyoto University</span>
  </div>

   <div class="talk-abstract">
    <strong>Abstract.</strong>
    We present a scenario in which time and Lorentzian signature emerge
from a Riemannian theory through a nontrivial scalar-field
 configuration. At short distances, the system is described by a
renormalizable scalar-tensor theory of gravity with a
 positive-definite metric. At long distances, under certain conditions,
it contains a massless spin-2 mode with a Lorentzian dispersion
 relation. This construction may evade the ghost problem of quadratic
 gravity. We also briefly discuss applications and the inclusion of the
 Standard Model.
  </div> 

</div> -->



<!-- =======================================================
     17 NOVEMBER
     ======================================================= -->

<!--<div class="talk-card talk-placeholder">

  <div class="talk-date">
    17 November 2026
  </div>

  <div class="talk-time">
  <span class="talk-utc">13:00 UTC</span>
  <span
    class="talk-local-time"
    data-utc="2026-11-17T13:00:00Z">
  </span>
</div>

  <h3 class="talk-title">
    Classical stability of ghostly field theories
  </h3>

  <div class="talk-speaker">
    <strong>Aaron Held</strong>
    <span class="talk-affiliation">École Normale Supérieure (ENS) Paris</span>
  </div>

  <div class="talk-abstract">
    <strong>Abstract.</strong>
    Higher-order time derivatives naturally arise in effective field theories, but the associated degrees of freedom are widely expected to cause catastrophic instabilities. In this talk, I highlight an unscrutinized logical step in folk no-go theorems: While it is proven that generic (nondegenerate) higher-derivative systems exhibit unbounded energy, we have no general no-go theorem that shows that the resulting dynamics must be fatally unstable. To the contrary, several rigorous stability results have recently been established.
    <br/> <br/>
    First, this talk will briefly review exemplary stable models in classical and quantum   mechanics, where analytical proof of stability relies on integrability (see other talks in this series for more extensive discussion of point-particle results). Here, my main focus will lie on the underlying physical insight: Stable models can be achieved if suitable self-interactions dominate and effectively decouple opposite-energy sectors at all sufficiently large configuration-space variables.
    <br/> <br/>
    In the main part of the talk, I will then concentrate on what we understand about ghostly classical field theories, with the main goal to bridge between rigorous mathematical theorems and the underlying physical understanding. For generic potential interactions, I will discuss why all sufficiently small, smooth, and localized perturbations decay back to the vacuum, despite the absence of a lower bound on the energy, i.e., why so-called "small-data global stability" theorems hold. For special potential interactions that follow the above physical insight, I will present numerical solutions that suggest global-in-time existence and stability of scattering solutions with arbitrarily large amplitudes. I will also briefly discuss the extension to derivative interactions, as relevant for gravity, and to stochastic initial data, as relevant for quantization.
    <br/> <br/>
    Finally, I offer a concrete practical application in the context of numerical relativity, where ghost degrees of freedom are crucial to enable well-posed time evolution in effective field theories of gravity. The latter is crucial to obtain systematic constraints from gravitational-wave observations of black-hole binaries.
  </div> 

</div>-->



<!-- =======================================================
     1 DECEMBER
     ======================================================= -->

<!--<div class="talk-card talk-placeholder">

  <div class="talk-date">
    1 December 2026
  </div>

  <div class="talk-time">
  <span class="talk-utc">13:00 UTC</span>
  <span
    class="talk-local-time"
    data-utc="2026-12-01T13:00:00Z">
  </span>
</div>

  <h3 class="talk-title">
    Confinement of ghosts and stability in higher derivative quantum gravity
  </h3>

  <div class="talk-speaker">
    <strong>Ilya L. Shapiro</strong>
    <span class="talk-affiliation">Universidade Federal de Juiz de Fora, Minas Gerais - Brazil. On sabbatical leave at the University of Zaragoza, Spain</span>
  </div>

  <div class="talk-abstract">
    <strong>Abstract.</strong>
    The presence of higher derivatives in the gravitational action is required for 
renormalizability in semiclassical and quantum gravity.  On the other hand, 
higher derivatives produce unphysical massive ghosts, making classical 
solutions unstable and quantum theory non-unitary. We discuss different 
aspects of this problem. In particular, trying to resolve the contradiction, 
we explore different possibilities related to the natural cut-off 
on the energy density of gravitons. If this density is far below the Planck 
order of magnitude, the ghost may be present in the particle spectrum of 
the theory, but it cannot be generated from the vacuum. The most promising 
scheme is related to superrenormalizable versions of quantum gravity. In 
this case, there may be a pair of complex conjugate massive poles and it is 
possible that the complex ghost-like states form normal bound states. For a 
while, this mechanism was described only for a simplified toy model that 
reproduces the general structure of the ghost-like poles. This model is far 
from the real quantum gravity. However, assuming that the same situation 
takes place for quantum gravity, such a mechanism may resolve the problem 
of ghosts. 
  </div>

</div> -->



<!-- =======================================================
     15 DECEMBER
     ======================================================= -->

<div class="talk-card talk-placeholder">

  <div class="talk-date">
    15 December 2026
  </div>

  <div class="talk-time">
  <span class="talk-utc">13:00 UTC</span>
  <span
    class="talk-local-time"
    data-utc="2026-12-15T13:00:00Z">
  </span>
</div>

  <h3 class="talk-title">
    Short talks
    <div style="padding-left: 0.5em; margin: 0.5em 0;">
    1. Soliton formation when space and time exhcange roles
    </div>
  </h3>

   <div class="talk-speaker">
    <strong><div style="padding-left: 0.5em; margin: 0.5em 0;">
    1. Takano Taira
    <span class="talk-affiliation">RIKEN, Quantum Computing, Japan</span>
    </div></strong>
  </div>

  <div class="talk-abstract">
    <strong>Abstract.</strong>
    Solitary waves are localized nonlinear waves that propagate without changing their shape. Solitons are a special class of solitary waves that retain their shapes even after colliding with one another. Such waves can emerge naturally from localized disturbances, as famously observed by John Scott Russell in 1834. Their emergence has subsequently been investigated in controlled water-wave experiments [1], while related solitary waves have also been observed in the ocean [2]. For integrable systems, conservation laws provide a powerful method for predicting the number and amplitudes of solitons that can emerge from a given initial disturbance [3].
    <br/> <br/>
    In this talk, I will explore what happens to this familiar phenomenon when the roles of space and time are exchanged. Such an interchange transforms conventional integrable equations, including the Korteweg–de Vries equation, into higher time-derivative field theories. Using conservation laws and numerical simulations, we investigate whether localized disturbances can still evolve into solitons. We find that conservation laws restrict the higher time-derivative KdV equation to two-soliton configurations, whose formation may be obstructed by singularities. In contrast, the higher time-derivative mKdV equation permits arbitrary numbers of solitons, with numerical simulations exhibiting spreading oscillations that remain finite in amplitude [4].
    <br/> <br/>
    References
    [1] J. L. Hammack and H. Segur, The Korteweg–de Vries equation and water waves. Part 2. Comparison with experiments, J. Fluid Mech. 65, 289–314 (1974).<br/> 
    [2] M. H. Alford et al., The formation and fate of internal waves in the South China Sea, Nature 521, 65–69 (2015).<br/>
    [3] Yu. A. Berezin and V. I. Karpman, Nonlinear evolution of disturbances in plasmas and other dispersive media, Sov. Phys. JETP 24, 1049–1056 (1967).<br/>
    [4] A. Fring, T. Taira, and B. Turner, Nonlinear evolution of disturbances in higher time-derivative theories, JHEP 09, 199 (2024).<br/>
  </div>

   <h3 class="talk-title">
    <div style="padding-left: 0.5em; margin: 0.5em 0;">
    2. Conformal bi-Hamiltonian structure in an interacting higher time derivative theory
    </div>
  </h3>


  <div class="talk-speaker">
    <strong><div style="padding-left: 0.5em; margin: 0.5em 0;">
    2. Alexander Felski
    <span class="talk-affiliation">AIMR, Tohoku University, Japan</span>
    </div></strong>
  </div>

   <div class="talk-abstract">
    <strong>Abstract.</strong>
    The Pais–Uhlenbeck model, a canonical example of a fourth-order differential system, is a paradigmatic example of higher time-derivative theories. Despite having an unbounded Ostrogradsky Hamiltonian, its multi-Hamiltonian structure, in conjunction with the Lie symmetries of the dynamical equation, can be utilized to construct distinct, but compatible, Poisson bracket formulations that preserve the system’s dynamics. Amongst other possibilities, this allows the recasting of the model in a positive definite manner while leaving the dynamical flow unchanged. 
    <br/> <br/>
    Introducing interactions to higher time-derivative theories, however, generally challenges their stability further and poses a difficult problem. 
    Going beyond the Pais-Uhlenbeck model, we here analyse an interacting extension of the theory, tied to the Hénon–Heiles system, which admits closed-form solutions. 
    Its dynamics preserves a bi-Hamiltonian structure, but only in a conformal sense: the two formulations agree up to a phase-space-dependent factor, amounting to a reparametrisation of time. 
    The behaviour of this phase-space-dependent factor signals where the structure breaks down and stability is lost.
  </div>
  
</div>

<!-- =======================================================
     26 JANUARY 2027
     ======================================================= -->

<div class="talk-card talk-placeholder">

  <div class="talk-date">
    26 January 2027
  </div>

  <div class="talk-time">
  <span class="talk-utc">13:00 UTC</span>
  <span
    class="talk-local-time"
    data-utc="2027-01-26T13:00:00Z">
  </span>
</div>

  <h3 class="talk-title">
    Higher derivates and ghosts through three centuries
  </h3>

  <div class="talk-speaker">
    <strong>Andrei Smilga</strong>
    <span class="talk-affiliation">University of Nantes</span>
  </div>

 <div class="talk-abstract">
    <strong>Abstract.</strong>
We outline the history of the research of dynamic systems including higher derivatives in the Lagrangian, The story starts in 1744 when Euler published a book where the Euler–Lagrange differential equations for a HD system were first written. The next
important landmarks were the papers of Ostrogradsky (1850) and of Pais and Uhlenbeck (1950). Many articles written in the second half of the last century were influenced by a misconception that was widespread at the time — it was believed that higher derivatives necessarily bring about a violation of unitarity. We understand today that this is not the case and there are many systems with benign ghosts where HD are present but unitarity is not violated. In this review, we present and discuss several examples of such (quantum) mechanical systems and 2D field theories. Then we will briefly discuss higher-derivative
gravity theories in 4 dimensions. In that case, the question whether the ghosts there are benign or not has a special status due to the absence of a nonperturbative Hamiltonian and does not have a definite answer yet. However, if one restricts oneself to classical theory, one can argue that the ghosts are benign (benign classical ghostly system is a system that needs an infinite time to reach a singularity, and it seems to the case both in ordinary and in HD gravity: the cosmic censorship conjecture implies that the singularities are always surrounded by horizons, and it takes an infinite time on the clocks of a distant observer to reach a horizon).
    <br/> 
Finally, I discuss supersymmetric HD theories: conformal supergravity, where the
ghosts are also probably benign, and then an interesting supersymmetric HD gauge theory
in 6 dimensions. It is rather beautiful: in particular, it is asymptotically free. Unfortunately, it is not unitary — ghosts are not benign there.
  </div>



</div>

<!-- =======================================================
     2 FEBRUARY 2027
     ======================================================= -->

<div class="talk-card talk-placeholder">

  <div class="talk-date">
    2 February 2027
  </div>

  <div class="talk-time">
  <span class="talk-utc">13:00 UTC</span>
  <span
    class="talk-local-time"
    data-utc="2027-02-02T13:00:00Z">
  </span>
</div>

  <h3 class="talk-title">
    Nonlocal Mechanics
  </h3>

  <div class="talk-abstract">
    <strong>Abstract.</strong>
    We present the connection between higher-order, infinite-order, and genuinely nonlocal Lagrangian systems. Starting from finite higher-derivative theories, we discuss the formal transition to infinite order and show how this motivates, but does not fully capture, genuine nonlocality. The latter is naturally formulated through functionals of the trajectory rather than infinite derivative expansions. Our presentation follows the framework developed in *Nonlocal Mechanics* by Carlos Heredia and Josep Llosa.
  </div>

  <div class="talk-speaker">
    <strong>Carlos Heredia Pimienta</strong>
    <span class="talk-affiliation">IAMM Research, Barcelona, Spain</span>
  </div>

</div>

<!-- =======================================================
     9 FEBRUARY
     ======================================================= -->

<div class="talk-card talk-placeholder">

  <div class="talk-date">
    9 February 2027
  </div>

  <div class="talk-time">
  <span class="talk-utc">13:00 UTC</span>
  <span
    class="talk-local-time"
    data-utc="2027-02-09T13:00:00Z">
  </span>
</div>

  <h3 class="talk-title">
    Title to be announced
  </h3>

  <div class="talk-speaker">
    <strong>Bhabani Prasad Mandal</strong>
    <span class="talk-affiliation">Banaras Hindu University</span>
  </div>

</div>

<!-- =======================================================
     16 FEBRUARY
     ======================================================= -->

<div class="talk-card talk-placeholder">

  <div class="talk-date">
    16 February 2027
  </div>

  <div class="talk-time">
  <span class="talk-utc">13:00 UTC</span>
  <span
    class="talk-local-time"
    data-utc="2027-02-16T13:00:00Z">
  </span>
</div>

  <h3 class="talk-title">
    Title to be announced
  </h3>

  <div class="talk-speaker">
    <strong>Takano Taira/Alexander Felski</strong>
    <span class="talk-affiliation">RIKEN/Tohoku University, AIMR</span>
  </div>

</div>

<!-- =======================================================
     2 March
     ======================================================= -->

<div class="talk-card talk-placeholder">

  <div class="talk-date">
    02 March 2027
  </div>

  <div class="talk-time">
  <span class="talk-utc">13:00 UTC</span>
  <span
    class="talk-local-time"
    data-utc="2027-03-02T13:00:00Z">
  </span>
</div>

  <h3 class="talk-title">
    Why we cannot avoid higher derivatives and what can we do about them
  </h3>

  <div class="talk-speaker">
    <strong>Philip Mannheim</strong>
    <span class="talk-affiliation">University of Connecticut</span>
  </div>

</div>

<!-- =======================================================
     16 March
     ======================================================= -->

<div class="talk-card talk-placeholder">

  <div class="talk-date">
    16 March 2027
  </div>

  <div class="talk-time">
  <span class="talk-utc">13:00 UTC</span>
  <span
    class="talk-local-time"
    data-utc="2027-03-16T13:00:00Z">
  </span>
</div>

  <h3 class="talk-title">
    TBA
  </h3>

  <div class="talk-speaker">
    <strong>Cédric Deffayet</strong>
    <span class="talk-affiliation">Laboratoire de Physique de l'École Normale Supérieure, Paris</span>
  </div>

</div>

<!-- =======================================================
     30 March
     ======================================================= -->

<div class="talk-card talk-placeholder">

  <div class="talk-date">
    30 March 2027
  </div>

  <div class="talk-time">
  <span class="talk-utc">13:00 UTC</span>
  <span
    class="talk-local-time"
    data-utc="2027-03-30T13:00:00Z">
  </span>
</div>

  <h3 class="talk-title">
    TBA
  </h3>

  <div class="talk-speaker">
    <strong>Luca Buoninfante</strong>
    <span class="talk-affiliation">University of Bari, Italy</span>
  </div>

</div>



<script>
(function () {

  const select = document.getElementById("timezone-select");
  const localTimes = document.querySelectorAll(".talk-local-time");

  if (!localTimes.length) return;

  /* Detect visitor's timezone */
  const detectedZone =
    Intl.DateTimeFormat().resolvedOptions().timeZone || "UTC";


  /* Convert all talk times */
  function updateTimes(zone) {

    localTimes.forEach(function(element) {

      const utcString = element.getAttribute("data-utc");
      const utcDate = new Date(utcString);

      if (isNaN(utcDate.getTime())) {
        element.textContent = "Invalid date";
        return;
      }

      try {

        const formatter = new Intl.DateTimeFormat(
          "en-GB",
          {
            timeZone: zone,
            weekday: "short",
            day: "numeric",
            month: "short",
            year: "numeric",
            hour: "2-digit",
            minute: "2-digit",
            hour12: false,
            timeZoneName: "short"
          }
        );

        element.textContent = formatter.format(utcDate);

      } catch (error) {

        element.textContent = utcDate.toLocaleString("en-GB");

      }

    });
  }


  /* Immediately show visitor's local time */
  updateTimes(detectedZone);


  /* If the timezone selector exists, populate it */
  if (select) {

    let zones = [];

    if (
      typeof Intl.supportedValuesOf === "function"
    ) {
      zones = Intl.supportedValuesOf("timeZone");
    } else {
      zones = [
        "Europe/London",
        "Europe/Paris",
        "Europe/Berlin",
        "Europe/Madrid",
        "America/New_York",
        "America/Chicago",
        "America/Denver",
        "America/Los_Angeles",
        "America/Sao_Paulo",
        "Asia/Jerusalem",
        "Asia/Kolkata",
        "Asia/Taipei",
        "Asia/Tokyo",
        "Australia/Sydney"
      ];
    }

    /* Add UTC explicitly */
    if (!zones.includes("UTC")) {
      zones.unshift("UTC");
    }

    /* Add detected timezone if necessary */
    if (!zones.includes(detectedZone)) {
      zones.unshift(detectedZone);
    }

    zones.forEach(function(zone) {

      const option = document.createElement("option");

      option.value = zone;
      option.textContent = zone.replace(/_/g, " ");

      if (zone === detectedZone) {
        option.selected = true;
      }

      select.appendChild(option);

    });


    select.addEventListener("change", function() {
      updateTimes(select.value);
    });

  }

})();
</script>



