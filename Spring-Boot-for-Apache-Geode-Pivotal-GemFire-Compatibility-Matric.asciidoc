#Introduction

_Spring Boot for Apache Geode & Pivotal GemFire_ (SBDG) is a Spring project building on _Spring Boot_, _Spring Data for Apache Geode/Pivotal GemFire_ (SDG) and _Spring Session for Apache Geode/Pivotal GemFire_ (SSDG), and ultimately the core _Spring Framework_ itself, to apply Spring concepts and Spring's highly powerful and consistent programming model to reliably, quickly and easily build either Apache Geode or Pivotal GemFire applications in a Spring context.

SBDG is a culmination of Spring Boot, SDG and SSDG and so, it is the most logical place to start when building Apache Geode or Pivotal GemFire applications with Spring.  It is an elegant blend of both "_convention_" (via Auto-configuration) and "_choice_", where _Spring Boot_ quietly backs away when you express explicit configuration to customize the behavior of your Spring application.

The purpose of this matrix is to give users an overview of the dependencies and compatible versions of all related Spring projects.

#Matrix

.Spring Project Acronym Definitions
[width="90%",options="header"]
|=============================================================
| Acronym | Definition                                       |
| SBDG    | Spring Boot for Apache Geode/Pivotal GemFire     |
| SD      | Spring Data                                      |
| SDG     | Spring Data for Apache Geode/Pivotal GemFire     |
| SSDG    | Spring Session for Apache Geode/Pivotal GemFire  |
|=============================================================


.Spring Project Version Compatibility Matrix
[width="90%",options="header"]
|========================================================================================================================
| SBDG  | Latest   | Spring Boot   | SDG            | SSDG          | Spring Framework | Apache Geode | Pivotal GemFire |
|------------------|---------------|----------------|---------------|------------------|--------------|-----------------|
| 1.0.x | 1.0.0.M4 | 2.0.8.RELEASE | 2.0.13.RELEASE | 2.0.8.RELEASE | 5.0.12.RELEASE   | 1.2.1        | 9.1.1           |
|========================================================================================================================
