:::layout

```{=html}
<div style="grid-column: 1 / -1;" class="hero panel">
  <div class="description">
    <div class="name">
      <h1 class="title">Duong Vu Cong Tuan</h1>
    </div>
    <div class="salute">
    <span>
      Hello! I'm Duong Vu Cong Tuan, a software developer and a senior at PTIT, Hanoi, Vietnam. I build things — mainly backend systems, distributed services, and the occasional shell from scratch.
    </span>
    </div>
  </div>
</div>
```



```{=html}
<section id="experience" class="panel">
  <h2 class="section-title">Experience</h2>

  <ul class="lib-list">
    <li>
      <div style="width: 100%;">
        <div class="header">
          <h3 class="title">Software Developer Intern</h3>
          <span class="date">July 2025 — August 2026</span>
        </div>
        
        <div class="company">
          Viettel IDC
        </div>

        <ul class="description bullet">
          <li>Developed DBaaS backend services, implementing core actions: database instances creation, slave promotion, backup
          restoration, and deletion </li>
          <li>Developed VM backup and restore features via third-party API integration.</li>
          <li>Migrated APIs from a monolithic architecture to microservices, implementing the Saga pattern</li>
          <li>Designed and implemented backend APIs for a database administration portal, supporting instance management, network configuration, and task reset operations.</li>
          <li>Built monitoring and configuration features for a proxy agent service, enabling real-time health tracking and dynamic system updates.</li>
          <li>Worked in a large distributed system built on OpenStack and other services</li>
        </ul>
        <div class="skill-list">
          <span class="skill">Spring Boot</span>
          <span class="skill">Python</span>
          <span class="skill">OpenStack</span>
          <span class="skill">Linux command</span>
          <span class="skill">Kafka</span>
        </div>
      </div>
    </li>

    <li>
      <div style="width: 100%;">
        <div class="header">
          <h3 class="title">Software Engineer Intern</h3>
          <span class="date">April 2025 — June 2025</span>
        </div>
        
        <div class="company">
          Viettel Digital Talent
        </div>
        Specialized training with:
        <ul class="description bullet">
          <li> Version Control System, Linux Operating System, Docker, SQL, Agile</li>
          <li>Web architecture, security and database in web development, web deployment and optimization</li>
          <li>Mini-project about load-testing system using Spring Boot, ELK Stack and Observability stack using Grafana and Prometheus</li>
        </ul>
      </div>
    </li>
  </ul>
</section>
<!-- Projects panel -->
<section id="projects" class="panel" style="grid-column: 1 / -1;">
  <h2 class="section-title">Projects</h2>

  <ol class="project-list" aria-label="Projects">
    <li>
      <div class="title">
        <span class="date">September 2026 - December 2026</span>
        <a href="https://github.com/PTIT-DTL-Project?tab=repositories">Web Grading System</a>
      </div>
      <div class="meta">
        <span class="authors">Author: Duong Vu Cong Tuan, Hoang Van Khuyen</span>
        <p class="description">
          Built the core backend and infrastructure for a full-stack automated grading platform for web programming courses, designing grading workflows powered by isolated Docker sandboxes to safely execute student submissions. Deployed the system on Kubernetes with Helm, automated GitOps CI/CD pipelines using GitHub Actions and Argo CD, and implemented full-stack observability with Prometheus, Grafana, and Tempo.
        </p>
        <div class="meta">
          <a class="skill">Java</a>
          <a class="skill">Spring Boot</a>
          <a class="skill">PostgreSQL</a>
          <a class="skill">Kafka</a>
          <a class="skill">Tempo</a>
          <a class="skill">Kubernetes</a>
          <a class="skill">Helm</a>
          <a class="skill">ArgoCD</a>
        </div>
      </div>
    </li>
    <li>
      <div class="title">
        <span class="date">January 2026 - January 2026</span>
        <a href="https://github.com/vucongtuanduong/codecrafters-shell-go1">
          Shell implementation from scratch in Go
        </a>
      </div>
      <div class="meta">
        <span class="authors">Author: Duong Vu Cong Tuan</span>
        <p class="description">
          A shell written from scratch in Go, supporting builtin commands (exit, echo, type, pwd, cd), executing external programs, navigation, quoting, redirection, autocompletion, pipelines and history with the help of Codecrafter platform
        </p>
        <div class="meta">
          <a class="skill">Go</a>
          <a class="skill">Bash</a>
        </div>
      </div>
    </li>


    <li>
      <div class="title">
        <span class="date">April 2025 - June 2025</span>
        <a href="https://github.com/Duong-Vu-Personal-Projects/load-testing-system">
          Load testing system
        </a>
      </div>
      <div class="meta">
        <span class="authors">Author: Duong Vu Cong Tuan</span>
        <p class="description">
          A fully dockerized system built with ReactJS and Spring Boot which allows user to create JMeter-like load test scenario in web, schedule, run, and view the visualization result of the test
        </p>
        <div class="meta">
          <a class="skill">Java</a>
          <a class="skill">Spring Boot</a>
          <a class="skill">ELK Stack</a>
          <a class="skill">MongoDB</a>
          <a class="skill">Prometheus</a>
          <a class="skill">Grafana</a>
          <a class="skill">JMeter</a>
          <a class="skill">Docker</a>
        </div>
      </div>
    </li>
  </ol>
</section>
```
:::
