---
permalink: /
title: "Zhongyuan Zhao's homepage!"
excerpt: "Biography"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---
{% include base_path %}

A larger team does not automatically accomplish more, and neither does a larger network. My research addresses the scientific challenge of coordinating interdependent components that compete for shared resources so that a system’s capabilities scale with its size, diversity, and complexity. By developing abstractions, algorithms, theoretical foundations, and machine learning methods for networked systems, I advance resource-allocation and orchestration mechanisms for efficient, resilient wireless networks and edge–cloud computing, and increasingly for urban transportation and multi-agent AI.

My current work spans combinatorial optimization, queueing networks, and decentralized architectures. Some of these interests grew out of my research in wireless systems, where I have extensive experience with RF front ends, physical-layer signal processing, and experimental testbeds. Wireless systems remain an active area of my research.

[Curriculum vitae]({{site.baseurl}}/files/zhongyuanzhao-cv.pdf) 

As a mentor, I help students develop transferable research skills and system-level thinking that let them move more freely across fields and industries throughout their careers.

*Rice undergraduate and master’s students interested in unpaid volunteer research opportunities are welcome to contact me.*

-----

Current and recent research topics <a name="highlight"></a>
======

- Distributed machine learning in tactical networks -- focus on joint computation offloading and routing (ICASSP'[24](https://ieeexplore.ieee.org/document/10447302), [25](https://ieeexplore.ieee.org/document/10888598), MilCom'[24](https://ieeexplore.ieee.org/document/10774011), Mobihoc'[25 poster](https://dl.acm.org/doi/pdf/10.1145/3704413.3765321), Asilomar'[25](/news/2025/10/differentiable-digital-twin-presented-at-Asilomar/), [arXiv](https://arxiv.org/pdf/2504.21721)) and distributed ML (ICLMCN'[25](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=11140566))
- Autonomous networking ([ICLR'23](https://openreview.net/forum?id=yHIIM9BgOo), IEEE [TWC'21](https://ieeexplore.ieee.org/document/9962800) ([arXiv](https://arxiv.org/abs/2109.05536)), [TWC'25](https://doi.org/10.1109/TWC.2025.3606741), ICASSP'[24](/publications/2023-09-13-congestion-aware-offloading.html),[23](/publications/2022-11-19-link-duty-cycle-backpressure.html),[22a](https://doi.org/10.1109/ICASSP43922.2022.9746926), [22b](https://doi.org/10.1109/ICASSP43922.2022.9747437), [21](https://doi.org/10.1109/ICASSP39728.2021.9414098), CAMSAP'[23](/publications/2023-09-26-enhanced-sp-backpressure.html), [Tutorial](/files/icmlcn_2024_tutorial__ml4wireless.pdf)) -- focus on graph (network)-based machine learning for distributed decisions & discrete problems
- AI radio: a neural OFDM receiver ([IEEE JSAC](https://doi.org/10.1109/JSAC.2021.3087241), [arXiv](https://arxiv.org/abs/1810.07181), [git](https://github.com/zhongyuanzhao/dl_ofdm), [post](/publications/2018-10-23-Deep-Waveform.html))
- Cloud radio access networks ([j.adhoc](https://doi.org/10.1016/j.adhoc.2020.102305), [post](/publications/2020-10-23-CoSeC-RAN.html))
- Dynamic spectrum access ([IEEE TVT](https://doi.org/10.1109/TVT.2019.2892867), [post](/publications/2019-02-01-CogTV.html); [M&SOM](https://doi.org/10.1287/msom.2018.0727), [manuscript](http://cbafiles.unl.edu/public/cbainternal/facStaffUploads/MSOM-template-final.pdf))
- Vehicular communications ([j.comcom](https://doi.org/10.1016/j.comcom.2018.05.009), [post](/publications/2018-09-01-Vehicle-to-Barrier.html))


News & Blogs <i class="fa fa-rss" aria-hidden="true"></i>
======

<ul>
{% assign posts = site.posts %}
{% assign talks = site.talks %}
{% assign news = site.news | concat: posts | concat: talks | sort: "date" | reverse %}

{% for post in news limit:10  %}
    <li>      
    {% if post.date %}<i style="color: gray;font-size: 0.7em;">{{ post.date | date: '%Y-%m-%d' }}</i> {% endif %}
    {% case post.collection %}
      {% when "news" %}
        <!-- No icon for news -->
      {% when "talks" %}
        <i class="fa fa-microphone" aria-hidden="true" title="Talk"></i>
      {% else %}
        <i class="fa fa-pen-nib" aria-hidden="true" title="Blog Post"></i>
    {% endcase %}
	  <span class="archive__item-title" itemprop="headline">
    {% if post.link %}
        <a href="{{ post.link }}">{{ post.title }}</a> <a href="{{ base_path }}{{ post.url }}" rel="permalink"><i class="fa fa-link" aria-hidden="true" title="permalink"></i><span class="sr-only">Permalink</span></a>
    {% else %}
        <a href="{{ base_path }}{{ post.url }}" rel="permalink">{{ post.title }}</a>
    {% endif %}
    </span>
    </li>
{% endfor %}
</ul>
[more...](/news/)


ChatGPT explains machine learning for wireless systems using [Tom Scott](https://www.youtube.com/@TomScottGo)'s style.<a name="chatgpt"></a>
======

>Machine learning has become a crucial player in wireless communications and networking in recent years. Essentially, it helps these systems make predictions and decisions more efficiently, leading to better performance, lower costs, and improved user experiences.
>
>Imagine you're a wireless network trying to serve a large crowd at a concert. With traditional methods, you might struggle to manage all the devices and data flying around, leading to slow connections, dropped calls, and unhappy customers.
>
>Enter machine learning! By using algorithms that can learn from past data and experiences, the network can better understand how to allocate its resources, prioritize different types of traffic, and optimize signal quality. It's like having a smart, data-driven traffic cop helping manage the crowd and ensure everyone has a good time.
>
>And the cool thing is, machine learning can keep learning and adapting, meaning it can keep improving over time as it handles more data and encounters new challenges. So, in a nutshell, machine learning helps wireless networks make smarter decisions and provide a better experience for users.

More
======

Current and former mentees
- [Yujun Ming](https://www.linkedin.com/in/yujun-ming-684078267/) (PhD student, 2024-present)
- [Negar Erfaniantaghvayi](https://www.linkedin.com/in/negar-erfanian93/) (PhD, graduated, 2023-2025)
- Rostyslav Olshevskyi (PhD student, 2023-2025)
- Setsuna Jiang (Undergraduate, 2024-present)
- [Bojan Radojicic](https://www.linkedin.com/in/radojicicbojan/) (Visiting undergraduate intern, summer 2022)
- Alex Carneiro de Sousa (Summer Undergraduate Research Fellowship (SURF), 2025)
- Carlos Alberto Gracia Melendez (Summer Undergraduate Research Fellowship (SURF), 2025)

Throughout my academic career, I've had the privilege of working with esteemed advisors including [Santiago Segarra](http://segarra.rice.edu/) (19-present), [Mehmet C. Vuran](http://cse.unl.edu/~mcvuran/) (13-19), [Zishu He](https://ieeexplore.ieee.org/author/37086032055) (06-09), and [Zhuming Chen](https://ieeexplore.ieee.org/author/37291477800) (04-06). Their mentorship has helped me become the researcher I am today, and I'm always grateful.

When not immersed in research, I enjoy reading, [finance](/portfolio/business-education/), and sports. I especially appreciate the Olympic Motto, "Citius, Altius, Fortius," which means "faster, higher, braver." I believe it encapsulates the spirit of always striving for improvement and pushing ourselves to be our best.

Thanks for visiting!
