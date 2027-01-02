---
layout: home
profile_picture:
  src: profile2.jpg
  alt: website picture
---

<style>
h2 {
  font-family: inherit; /* Inherit from body instead of 'Times New Roman' */
  font-weight: bold; /* or 'normal' if you prefer */
  font-size: 1.5em;
  color: #000;
}
h3 {
  font-family: inherit;
  font-weight: bold;
}
.home,
.home p,
.home li {
  font-size: 17px;
}
.profile-links a {
  margin-right: 18px;
  white-space: nowrap;
}
.profile-links svg {
  width: 17px;
  height: 17px;
  margin-right: 6px;
  vertical-align: -2px;
}
</style>

<p>
I am a final-year Ph.D. student in Computer Science at the University of Illinois Urbana-Champaign, working with Professor <a href="https://pbg.cs.illinois.edu">Brighten Godfrey</a>. I build systems for LLM inference and RL post-training that learn online from live workloads, including LLM request routing, inference job scheduling and GPU capacity planning.
</p>

<p>
I also work closely with Professor <a href="https://radhikam.web.illinois.edu/">Radhika Mittal</a> on multi-cluster request routing for microservices, and have worked on verification for cluster management systems. Before that, I earned my B.S. and M.S. in Computer Science at UNIST, South Korea, working with Professor <a href="https://sites.google.com/site/myeongjae/">Myeongjae Jeon</a> on GPU sharing for ML training.
</p>

<p>
<span style="font-weight: 600;">I am on the 2027 industry job market!</span> I am looking for full-time research and engineering roles in LLM inference, AI infrastructure and GPU cluster management.
</p>

<p class="profile-links">
 <a href="/cv.pdf"><svg viewBox="0 0 24 24" aria-hidden="true" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><path d="M14 2v6h6M16 13H8M16 17H8M10 9H8"/></svg>Resume</a>
 <a href="https://www.linkedin.com/in/gangmuk"><svg viewBox="0 0 24 24" aria-hidden="true" fill="currentColor"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 0 1-2.063-2.065 2.064 2.064 0 1 1 2.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>LinkedIn</a>
 <a href="https://github.com/gangmuk"><svg viewBox="0 0 16 16" aria-hidden="true" fill="currentColor"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8z"/></svg>GitHub</a>
</p>


## News
<style>
  .news-scroll-wrap {
    position: relative;
    width: 100%;
    margin-top: 6px;
  }
  .news-list {
    height: 266px;
    overflow-y: scroll;
    padding: 6px 18px 0 0;
    margin-top: 0;
    border-radius: 6px;
    scrollbar-width: none;
  }
  .news-list::-webkit-scrollbar {
    width: 0;
    height: 0;
  }
  .news-scrollbar {
    position: absolute;
    top: 0;
    right: 5px;
    width: 8px;
    height: 266px;
    background: #f3f3f3;
    border-radius: 8px;
    pointer-events: none;
  }
  .news-scrollbar-thumb {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    min-height: 24px;
    background: #b3b3b3;
    border-radius: 8px;
  }
  .news-item {
    display: flex;
    margin-bottom: 8px;
  }
  .news-date {
    min-width: 100px;
    color: #666;
    font-size: 0.9em;
    padding-top: 2px;
  }
  .news-content {
    flex: 1;
    color: #333;
  }
</style>

<div class="news-scroll-wrap">
<div class="news-list" id="news-list">

  <div class="news-item">
    <div class="news-date">Dec, 2026</div>
    <div class="news-content">
      New paper: <em><b>Tarot: Optimizing RL Post-Training with Predictive Filter and Group-Utility-Aware Scheduler</b></em>, from my internship at Microsoft Research. <a href="https://arxiv.org/abs/2612.41639">Paper</a>
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">Nov, 2026</div>
    <div class="news-content">
      New post: <a href="/koi/">how Koi plans LLM inference fleets</a>. The code is open source! <a href="https://github.com/Tandemn-Labs/tandemn-koi">Code</a>
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">Oct, 2026</div>
    <div class="news-content">
      New paper: <em><b>Koi: Evidence-Guided, Self-Calibrating Planning for Multi-Cloud, Heterogeneous LLM Inference Fleets</b></em>. <a href="https://arxiv.org/abs/2610.24355">Paper</a>
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">Sep, 2026</div>
    <div class="news-content">
      <em><b>The Cloud Should Adapt to Its Applications, Not the Other Way Around!</b></em> was accepted to <a href="https://conferences.sigcomm.org/hotnets/2026/program.html">HotNets '26</a>!
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">Jun, 2026</div>
    <div class="news-content">
      New paper: <em><b>Lodestar: An Online-Learning LLM Inference Router</b></em>. <a href="https://arxiv.org/abs/2606.00946">Paper</a> · <a href="https://github.com/gangmuk/Lodestar">Code</a>
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">Jun, 2026</div>
    <div class="news-content">
      New Tandemn blog post: <a href="https://tandemn.com/blog/gangmuk-ep-3">Six LLM Cost Surprises</a>, on what drives the cost of LLM serving.
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">May, 2026</div>
    <div class="news-content">
      Started my internship at Microsoft Research in the RiSE group.
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">Apr, 2026</div>
    <div class="news-content">
      New Tandemn blog post: <a href="https://tandemn.com/blog/gangmuk-ep-2">Optimizing LLM Inference</a>, a benchmark study of parallelism, GPU count and cost.
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">Apr, 2026</div>
    <div class="news-content">
      My first Tandemn blog post: <a href="https://tandemn.com/blog/gangmuk-ep-1">Why LLM Clusters Underperform</a>.
    </div>
  </div>

  <!-- <div class="news-item">
    <div class="news-date">May, 2026</div>
    <div class="news-content">
      I have been building self-optimizing LLM inference infrastructure with Tandemn. It is fully open-source. Check it out! <a href="https://github.com/Tandemn-Labs/tandemn-system">Tandemn-system</a>.
    </div>
  </div> -->

  <div class="news-item">
    <div class="news-date">Jul, 2025</div>
    <div class="news-content">
      <em><b>SLATE: Service Layer Traffic Engineering</b></em> was accepted to <em>NSDI '26</em>!
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">Jan, 2025</div>
    <div class="news-content">
      Started the internship at ByteDance, Compute Infra team, Seattle. Cloud-native infrastructure for GenAI inference. (project <a href="https://github.com/vllm-project/aibrix">AIBrix</a>)
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">Sep, 2024</div>
    <div class="news-content">
      <em><b>Opportunities and Challenges in Service Layer Traffic Engineering</b></em> was accepted to <a href="https://conferences.sigcomm.org/hotnets/2024/accepted.html">HotNets '24</a>! See you at Irvine, CA!
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">Apr, 2024</div>
    <div class="news-content">
      <em><b>Kivi</b></em> was accepted to USENIX ATC '24! Thank USENIX ATC for the travel grant.
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">Nov, 2023</div>
    <div class="news-content">
      Gave a talk at KubeCon '23 about <em>Kivi</em>, Chicago, IL. <a href="https://www.youtube.com/watch?v=EEj8ptQmZmY&t=1s">talk</a>
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">Nov, 2023</div>
    <div class="news-content">
      Gave a talk at EnvoyCon '23 about <em>SLATE</em>, Chicago, IL. <a href="https://youtu.be/iBQaaGBQVMA?si=8dB91JyVAFoTUVUj">talk</a>
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">Mar, 2023</div>
    <div class="news-content">
      Gave a talk at IstioCon '23 about <em>SLATE</em>, Virtual.
    </div>
  </div>
</div>
<div class="news-scrollbar" aria-hidden="true">
  <div class="news-scrollbar-thumb" id="news-scrollbar-thumb"></div>
</div>
</div>

<script>
(function() {
  var newsList = document.getElementById("news-list");
  var thumb = document.getElementById("news-scrollbar-thumb");
  if (!newsList || !thumb) return;

  function updateThumb() {
    var viewport = newsList.clientHeight;
    var content = newsList.scrollHeight;
    var maxScroll = content - viewport;

    if (maxScroll <= 0) {
      thumb.style.height = "100%";
      thumb.style.transform = "translateY(0)";
      return;
    }

    var ratio = viewport / content;
    var thumbHeight = Math.max(24, viewport * ratio);
    var travel = viewport - thumbHeight;
    var top = (newsList.scrollTop / maxScroll) * travel;

    thumb.style.height = thumbHeight + "px";
    thumb.style.transform = "translateY(" + top + "px)";
  }

  newsList.addEventListener("scroll", updateThumb);
  window.addEventListener("resize", updateThumb);
  window.addEventListener("load", updateThumb);
  updateThumb();
})();
</script>

<div style="margin-bottom: 40px;"></div>

## Industry Experience

<style>
.experience-item {
  margin-bottom: 22px;
}
.experience-role {
  color: #333;
}
.experience-company {
  color: #000;
}
.experience-location {
  color: #666;
  font-style: italic;
}
.experience-org {
  color: #000;
  font-size: 1.08em;
}
.org-name {
  font-weight: 600;
}
.experience-org > a, .experience-org > a:visited {
  color: #000;
}
.experience-org > a:hover {
  color: #000;
  text-decoration: underline;
}
.org-links {
  color: #666;
  margin-left: 0.5em;
}
.experience-summary {
  color: #333;
  margin-top: 2px;
}
</style>

<div class="experience-list">

  <div class="experience-item">
    <div class="experience-details">
      <div class="experience-org"><span class="org-name">Microsoft Research</span>, <a href="https://www.microsoft.com/en-us/research/group/research-software-engineering-rise/">RiSE Group</a></div>
      <div class="experience-location">Research Intern · Redmond, WA · May 2026 – Aug 2026</div>
      <div class="experience-summary">Improved RL post-training goodput by predicting which rollouts will be useful training data and discarding the rest early. Reached target accuracy 1.60× faster on multi-turn agentic tasks.</div>
    </div>
  </div>

  <div class="experience-item">
    <div class="experience-details">
      <div class="experience-org"><a class="org-name" href="https://tandemn.com/">Tandemn</a> <span class="org-links">Blog posts: <a href="https://tandemn.com/blog/gangmuk-ep-1" title="Why LLM Clusters Underperform">1</a>, <a href="https://tandemn.com/blog/gangmuk-ep-2" title="Optimizing LLM Inference">2</a>, <a href="https://tandemn.com/blog/gangmuk-ep-3" title="Six LLM Cost Surprises">3</a>, <a href="/koi/" title="How Koi plans LLM inference fleets">4</a></span></div>
      <div class="experience-location">ML Infra Researcher · Remote · Aug 2025 – Sep 2026</div>
      <div class="experience-summary">Built a self-calibrating planner that schedules LLM inference jobs across heterogeneous GPU clusters. 1.18× higher goodput at 20% lower cost per token on 104 GPUs.</div>
    </div>
  </div>

  <div class="experience-item">
    <div class="experience-details">
      <div class="experience-org"><span class="org-name">ByteDance</span>, <a href="https://github.com/vllm-project/aibrix">AIBrix Team</a> (LLM compute infrastructure)</div>
      <div class="experience-location">Research Intern · Bellevue, WA · Jan 2025 – Jun 2025</div>
      <div class="experience-summary">Built an online-learning LLM request router that learns directly from live traffic. Cut time to first token by 1.41× on average. 14 merged pull requests to AIBrix.</div>
    </div>
  </div>

  <div class="experience-item">
    <div class="experience-details">
      <div class="experience-org"><a class="org-name" href="https://rebellions.ai/">Rebellions</a></div>
      <div class="experience-location">Software Engineer · Seongnam, Korea · Jun 2021 – Apr 2022</div>
      <div class="experience-summary">Built the software stack connecting a deep learning runtime to an SoC emulator, and found 30 bugs in AI accelerator kernels.</div>
    </div>
  </div>

  <div class="experience-item">
    <div class="experience-details">
      <div class="experience-org"><span class="org-name">Ghent University</span>, <a href="https://media.idlab.ugent.be/">IDLab-MEDIA</a></div>
      <div class="experience-location">Research Intern · Ghent, Belgium · Jul 2017 – Aug 2017</div>
    </div>
  </div>
</div>

## Publications
<style>
  .pub-item {
    display: flex;
    margin-bottom: 20px;
    align-items: baseline;
  }
  .pub-venue {
    min-width: 120px;
    font-weight: bold;
    font-size: 1.0em;
    padding-right: 16px;
    flex-shrink: 0;
  }
  .pub-details {
    flex: 1;
    font-family: Charter, Georgia, Helvetica, Arial, sans-serif;
    font-size: 17px;
    line-height: 1.5;
  }
  .pub-title {
    font-size: 17px;
  }
  .pub-authors {
    margin: 2px 0;
    font-style: italic;
  }
  .pub-conf-details {
    margin: 2px 0;
  }
  .pub-note {
    font-size: 14px;
    color: #666;
    margin-top: 1px;
  }
</style>

<div class="pub-list">
  <div class="pub-item">
    <div class="pub-venue">arXiv</div>
    <div class="pub-details">
      <div class="pub-title">Tarot: Optimizing RL Post-Training with Predictive Filter and Group-Utility-Aware Scheduler <span style="font-weight: normal; font-size: 0.9em;">[<a href="https://arxiv.org/abs/2612.41639">paper</a>]</span></div>
      <div class="pub-authors"><ins>Gangmuk Lim</ins><sup>*</sup>, Aneesh Durg<sup>*</sup>, P. Brighten Godfrey, Christopher J. Rossbach, Aashaka Shah, Roshan Dathathri</div>
      <div class="pub-conf-details">arXiv preprint arXiv:2612.41639, 2026.</div>
      <div class="pub-note">(* co-first author)</div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-venue">HotNets'26</div>
    <div class="pub-details">
      <div class="pub-title">The Cloud Should Adapt to Its Applications, Not the Other Way Around! <span style="font-weight: normal; font-size: 0.9em;">[<a href="https://conferences.sigcomm.org/hotnets/2026/program.html">paper</a>]</span></div>
      <div class="pub-authors">Sachin Ashok<sup>*</sup>, Karuna Grewal<sup>*</sup>, Talha Waheed, <ins>Gangmuk Lim</ins>, Gerard Matthew, Aditya S Prerepa, P. Brighten Godfrey, Justin Hsu, Radhika Mittal</div>
      <div class="pub-note">(* co-first author)</div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-venue">arXiv</div>
    <div class="pub-details">
      <div class="pub-title">Koi: Evidence-Guided, Self-Calibrating Planning for Multi-Cloud, Heterogeneous LLM Inference Fleets <span style="font-weight: normal; font-size: 0.9em;">[<a href="https://arxiv.org/abs/2610.24355">paper</a>] [<a href="https://github.com/Tandemn-Labs/tandemn-koi">code</a>] [<a href="https://tandemn.com/blog/koi">blog</a>]</span></div>
      <div class="pub-authors">Mankeerat Sidhu<sup>*</sup>, <ins>Gangmuk Lim</ins><sup>*</sup>, Hetarth Chopra, Maximillian Eisenberg, Quan Hao Ng, Aryan Gosaliya, Shu Liu, Luka Govedič, Jiaxin Shan, Hongkuan Zhou, Vikram Sharma Mailthody, P. Brighten Godfrey, Ion Stoica</div>
      <div class="pub-conf-details">arXiv preprint arXiv:2610.24355, 2026.</div>
      <div class="pub-note">(* co-first author)</div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-venue">arXiv</div>
    <div class="pub-details">
      <div class="pub-title">Lodestar: An Online-Learning LLM Inference Router <span style="font-weight: normal; font-size: 0.9em;">[<a href="https://arxiv.org/abs/2606.00946">paper</a>] [<a href="https://github.com/gangmuk/Lodestar">code</a>]</span></div>
      <div class="pub-authors"><ins>Gangmuk Lim</ins>, Wanyu Zhao, Brighten Godfrey, Jiaxin Shan, Le Xu, Liguang Xie</div>
      <div class="pub-conf-details">arXiv preprint arXiv:2606.00946, 2026.</div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-venue">NSDI'26</div>
    <div class="pub-details">
      <div class="pub-title">SLATE: Service Layer Traffic Engineering <span style="font-weight: normal; font-size: 0.9em;">[<a href="https://www.usenix.org/conference/nsdi26/presentation/lim">paper</a>] [<a href="https://github.com/ServiceLayerNetworking/SLATE">code</a>]</span></div>
      <div class="pub-authors"><ins>Gangmuk Lim</ins><sup>*</sup>, Aditya Prerepa<sup>*</sup>, Brighten Godfrey, Radhika Mittal</div>
      <div class="pub-conf-details">23rd USENIX Symposium on Networked Systems Design and Implementation (NSDI), 2026.</div>
      <div class="pub-note">(* co-first author)</div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-venue">arXiv</div>
    <div class="pub-details">
      <div class="pub-title">AIBrix: Towards Scalable, Cost-Effective Large Language Model Inference Infrastructure <span style="font-weight: normal; font-size: 0.9em;">[<a href="https://arxiv.org/abs/2504.03648">paper</a>] [<a href="https://github.com/vllm-project/aibrix">code</a>]</span></div>
      <div class="pub-authors">AIBrix team</div>
      <div class="pub-conf-details">arXiv:2504.03648, March 2025.</div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-venue">HotNets'24</div>
    <div class="pub-details">
      <div class="pub-title">Opportunities and Challenges in Service Layer Traffic Engineering <span style="font-weight: normal; font-size: 0.9em;">[<a href="https://conferences.sigcomm.org/hotnets/2024/papers/hotnets24-107.pdf">paper</a>]</span></div>
      <div class="pub-authors"><ins>Gangmuk Lim</ins><sup>*</sup>, Aditya Prerepa<sup>*</sup>, Brighten Godfrey, Radhika Mittal</div>
      <!-- <div class="pub-conf-details">In Proceedings of the 23rd ACM Workshop on Hot Topics in Networks (HotNets'24), Irvine, California, November 2024.</div> -->
      <div class="pub-note">(* co-first author)</div>
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-venue">USENIX ATC'24</div>
    <div class="pub-details">
      <div class="pub-title">Kivi: Verification for Cluster Management <span style="font-weight: normal; font-size: 0.9em;">[<a href="https://www.usenix.org/conference/atc24/presentation/liu-bingzhe">paper</a>] [<a href="https://github.com/bingzheliu/Kivi">code</a>]</span></div>
      <div class="pub-authors">Bingzhe Liu, <ins>Gangmuk Lim</ins>, Ryan Beckett, P. Brighten Godfrey.</div>
      <!-- <div class="pub-conf-details">In Proceedings of the 2024 USENIX Annual Technical Conference (USENIX ATC'24), Santa Clara, CA, July 2024.</div> -->
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-venue">USENIX ATC'21</div>
    <div class="pub-details">
      <div class="pub-title">Zico: Efficient GPU Memory Sharing for Concurrent DNN Training <span style="font-weight: normal; font-size: 0.9em;">[<a href="https://www.usenix.org/conference/atc21/presentation/lim">paper</a>]</span></div>
      <div class="pub-authors"><ins>Gangmuk Lim</ins>, Jeongseob Ahn, Wencong Xiao, Youngjin Kwon, Myeongjae Jeon.</div>
      <!-- <div class="pub-conf-details">In Proceedings of the 2021 USENIX Annual Technical Conference (USENIX ATC'21), July 2021.</div> -->
    </div>
  </div>

  <div class="pub-item">
    <div class="pub-venue">ICDE'20</div>
    <div class="pub-details">
      <div class="pub-title">Approximate Quantiles for Data Center Telemetry Monitoring <span style="font-weight: normal; font-size: 0.9em;">(short paper)</span> <span style="font-weight: normal; font-size: 0.9em;">[<a href="https://arxiv.org/abs/1906.00228">paper</a>]</span></div>
      <div class="pub-authors"><ins>Gangmuk Lim</ins>, Mohamed Hassan, Ze Jin, Stavros Volos, Myeongjae Jeon.</div>
      <!-- <div class="pub-conf-details">In Proceedings of the 36th IEEE International Conference on Data Engineering (ICDE'20), Dallas, Texas, April 2020.</div> -->
    </div>
  </div>
</div>

## Other facts about me

Most likely, you can find me on the 3rd floor of the Siebel Center for Computer Science in Urbana, IL, or at a cafe in Urbana-Champaign.

### Backpacking
In the past, I enjoyed rather extreme backpacking trips, mostly solo trips. Extreme as in no plan, no reservation (hotel or transportation), just a backpack and taking a flight to a new place by myself, not knowing where to go other than the first city. It is like an unopened gift box. I did it intentionally to meet as many new and diverse people as possible and hidden gems in the world. And it definitely worked.
This extreme style of traveling started with a solo backpacking trip to Japan when I was 15, where I lost all the cash I had and cried on a random street.
I have been to Japan, Thailand, India, Nepal, Myanmar, Cambodia, Morocco, most of Europe except the north, and more. 
<br>

### Sports
I love doing all different kinds of sports such as basketball, freediving, tennis, swimming, and more. Half of my joints are already gone...
<br>

### Coffee
I love coffee, especially light-roasted coffee brewed as pour-over. Some of the roasteries that I really like are Sey Coffee (NYC, NY), DAK Coffee Roasters (Rotterdam, Netherlands), Coffee Place (Gyeongju, Korea), Kuraso Coffee (Kyoto, Japan), Gwang Coffee (Jeonju, Korea), and Metric (Chicago, IL). If you know of a great cafe or roastery, please email me!
<br>
