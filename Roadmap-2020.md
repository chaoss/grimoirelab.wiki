# Introduction

**GrimoireLab** was born with the purpose of offering a **free, libre and open source data analysis platform** for IT enthusiasts who want a better understanding of software development processes.

In GrimoireLab we develop tools to analyze any project you might be interested in. We help developers and managers to make better decisions for their daily work. Our tools are ready to analyze data on the most important platforms for software development and are also designed for the research and academic community.

We believe in open source and in empirical analysis. We think there is a lack of these tools in the data analysis ecosystem. Our goal is to be the reference platform to analyze software projects and to improve the knowledge and innovation in the field of software engineering.

This document enumerates the steps we will take to achieve that goal and how the platform should evolve during **2020**.
Our actions will be grouped into five main themes: **data retrieval**, **data management**, **data visualization**, **monitoring**, and **releases**. Below you can find the topics we are going to work on. You can also track all the activity on this [board](https://github.com/chaoss/grimoirelab/projects/1).

Take into account this information **IS FOR INFORMATIONAL PURPOSES ONLY** and **IS SUBJECT TO CHANGE WITHOUT NOTICE**.

# Actions for 2020

* **Data retrieval**
  - [ ] Use Arthur as the only scheduler to fetch and retrieve data - ([#350](https://github.com/chaoss/grimoirelab/issues/350))
  - [ ] Remove support of data retrieval in Mordred - ([#350](https://github.com/chaoss/grimoirelab/issues/350))

* **Data management**
  - [ ] Develop API to store/access raw data - ([#349](https://github.com/chaoss/grimoirelab/issues/349))
  - [ ] Release new version of Bestiary to manage projects - ([#304](https://github.com/chaoss/grimoirelab/issues/304))
  - [ ] Integrate Bestiary with Mordred - ([#304](https://github.com/chaoss/grimoirelab/issues/304))
  - [ ] Develop SortingHat as a web service - ([#347](https://github.com/chaoss/grimoirelab/issues/347))
  - [ ] Create UI to manage analysis scope: projects, data sources, and
repositories - ([#348](https://github.com/chaoss/grimoirelab/issues/348))

* **Data visualization**
  - [x] Support Open Distro for ElasticSearch - ([#219](https://github.com/chaoss/grimoirelab/issues/219))
  - [ ] Improve panels management

* ****Monitoring****
  - [ ] Design UI to visualize Arthur tasks and jobs - ([#351](https://github.com/chaoss/grimoirelab/issues/351))
  - [ ] Enhance log messages

* **Releases**
  - [ ] Develop tools for automated releases and to upgrade the stack - ([#240](https://github.com/chaoss/grimoirelab/issues/240))
  - [ ] Communicate clearly changes on the platform - ([#240](https://github.com/chaoss/grimoirelab/issues/240))
  - [ ] Redefine how to release artifacts (docker images, pip packages,
tarballs) - ([#240](https://github.com/chaoss/grimoirelab/issues/240))