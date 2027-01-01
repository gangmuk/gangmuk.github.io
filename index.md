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
</style>

<p>
I am a final-year Ph.D. student in the Computer Science Department at the University of Illinois Urbana-Champaign, where I work with Professor <a href="https://pbg.cs.illinois.edu">Brighten Godfrey</a> and collaborate closely with Professor <a href="https://radhikam.web.illinois.edu/">Radhika Mittal</a>. Before that, I earned my B.S. and M.S. in Computer Science at UNIST, South Korea, working with Professor <a href="https://sites.google.com/site/myeongjae/">Myeongjae Jeon</a>.
</p>

<p>
I build systems for LLM inference and RL post-training that learn online from live workloads, including LLM request routing, inference job scheduling and GPU capacity planning. I have also worked on multi-cluster request routing for microservices and verification for cluster management systems. <b>I am on the 2027 job market, looking for full-time industry roles.</b>
</p>

<p>
Most likely, you can find me on the 3rd floor of the Siebel Center for Computer Science in Urbana, IL, or at a cafe in Urbana-Champaign.
</p>

<p>
 <a href="http://linkedin.com/in/gangmuk">LinkedIn</a>, <a href="http://github.com/gangmuk">GitHub</a>, <a href="http://gangmuk.github.io/cv.pdf">CV</a>
</p>


## News!
<style>
  .news-scroll-wrap {
    position: relative;
    width: 100%;
    margin-top: 6px;
  }
  .news-list {
    height: 260px;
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
    height: 260px;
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
      New post: <a href="/koi/"><em><b>Koi: Evidence-Guided, Self-Calibrating Planning for Multi-Cloud, Heterogeneous LLM Inference Fleets</b></em></a>. The paper is out, and the code is open source! <a href="https://arxiv.org/abs/2610.24355">Paper</a> · <a href="https://github.com/Tandemn-Labs/tandemn-koi">Code</a>
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">May, 2026</div>
    <div class="news-content">
      I will be interning at Microsoft Research in the RiSE group this summer!
    </div>
  </div>

  <div class="news-item">
    <div class="news-date">May, 2026</div>
    <div class="news-content">
      My first Tandemn blog post has been released. Check it out! <a href="https://tandemn.com/blog/3">Your LLM Inference Cluster Is Probably Operating Suboptimally</a>.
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

## Experiences

<style>
.experience-item {
  display: flex;
  margin-bottom: 20px;
}
.experience-date {
  min-width: 180px;
  padding-right: 20px;
  color: #000;
  flex-shrink: 0;
}
.experience-details {
  flex: 1;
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
</style>

<div class="experience-list">

  <div class="experience-item">
    <div class="experience-date">May 2026 - Aug 2026</div>
    <div class="experience-details">
      <div class="experience-company">Microsoft Research <a href="https://www.microsoft.com/en-us/research/group/research-software-engineering-rise/">RiSE</a> Group, Research Intern</div>
      <!-- <div class="experience-role">Research Intern</div> -->
      <div class="experience-location">Redmond, WA</div>
    </div>
  </div>

  <div class="experience-item">
    <div class="experience-date">Aug 2025 - Sep 2026</div>
    <div class="experience-details">
      <div class="experience-role"><a href="https://tandemn.com/">Tandemn</a>, ML Infra Researcher</div>
      <!-- <div class="experience-company">Tandemn</div> -->
      <div class="experience-location">Remote</div>
    </div>
  </div>

  <div class="experience-item">
    <div class="experience-date">Jan 2025 - Jun 2025</div>
    <div class="experience-details">
      <div class="experience-role">ByteDance <a href="https://github.com/vllm-project/aibrix">AIBrix</a> Team, Research Intern</div>
      <!-- <div class="experience-company"></div> -->
      <div class="experience-location">Bellevue, WA</div>
    </div>
  </div>

  <div class="experience-item">
    <div class="experience-date">Jun 2021 - Apr 2022</div>
    <div class="experience-details">
      <div class="experience-role"><a href="https://rebellions.ai/">Rebellions</a>, Software Engineer</div>
      <!-- <div class="experience-company">Rebellions</div> -->
      <div class="experience-location">Seongnam, Korea</div>
    </div>
  </div>

  <div class="experience-item">
    <div class="experience-date">Jul 2017 - Aug 2017</div>
    <div class="experience-details">
      <div class="experience-role">Ghent University <a href="https://media.idlab.ugent.be/">IDLab-MEDIA</a>, Research Intern</div>
      <!-- <div class="experience-company"></div> -->
      <div class="experience-location">Ghent, Belgium</div>
    </div>
  </div>
</div>

## Publication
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
    font-size: 16px;
    line-height: 1.5;
  }
  .pub-title {
    font-size: 16px;
  }
  .pub-authors {
    margin: 2px 0;
    font-style: italic;
  }
  .pub-conf-details {
    margin: 2px 0;
  }
  .pub-note {
    font-size: 13px;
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

### Backpacking
In the past, I enjoyed rather extreme backpacking trips, mostly solo trips. Extreme as in no plan, no reservation (hotel or transportation), just a backpack and taking a flight to a new place by myself, not knowing where to go other than the first city. It is like an unopened gift box. I did it intentionally to meet as many new and diverse people as possible and hidden gems in the world. And it definitely worked.
This extreme style of traveling started from a solo backpacking that I made at 15 years old to Japan where I lost all the cashes I had and cried on a random street.
The places I have been are from Japan, Thailand, India, Nepal, Myammar, Cambodia, Morroco, all Europe countries except for the north part, etc. 
<br>

### Sports
I love doing all different kinds of sports such as basketball, freediving, tennis, swimming, and more. So, half of my joints already have been gone...
<br>

### Coffee
I love coffee, especially light-roasted coffee brewed as pour-over. Some of the roasteries that I really like are Sey Coffee (NYC, NY), DAK Coffee Roasters (Rotterdam, Netherlands), Coffee Place (Gyeongju, Korea), Kuraso Coffee (Kyoto, Japan), Gwang Coffee (Jeonju, Korea), and Metric (Chicago, IL). If you know of a great cafe or roastery, please email me!
<br>
