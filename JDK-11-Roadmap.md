# JDK 11 Roadmap

## Qualification process

[![JDK 11 Qualification Process](images/merritt-jdk-11-qualification-1440.png)](images/src/merritt-jdk-11-qualification.pdf)

## Build / Deployment / Confirmation Process

[![JDK 11 Build & Deployment Process](images/merritt-jdk-11-build-deploy-1440.png)](images/src/merritt-jdk-11-build-deploy.pdf)

---

## Continuous Delivery

### Process 

(per Smart, "Real-World Strategies")

- use Maven VERSIONS plugin, not RELEASE plugin
- developers always work on a SNAPSHOT version, e.g. 1.0-SNAPSHOT
- Jenkins sets RC version at start of build pipeline, 1.0-{build number}
- Jenkins creates release branch, commits modified POMs to release branch
  - if integration tests fail, release branch is deleted

Additional tricks/issues (per Marín-Pérez, "Scalable CD"):

- `mvn versions:use-latest-releases` to handle dependencies
- build trigger rules need to be edited to prevent CI from re-triggering
  build (?) -- see slides for workflows

## References

### Maven & Continuous Delivery

- [MNG-5576: Allow continuous delivery friendly versions](https://issues.apache.org/jira/browse/MNG-5576) 
- "[Maven Release Plugin: Dead and Buried](https://axelfontaine.com/blog/dead-burried.html)", Axel Fontaine, 2016-04-15
- "Real-World Strategies for Continuous Delivery with Maven and Jenkins", John Ferguson Smart, 2013-02-01 ([YouTube](http://youtu.be/McTZtyb9M38), [SlideShare](https://www.slideshare.net/wakaleo/continuous-deliverywithmaven))
- "Scalable Continuous Deployment with Maven", Abraham Marín-Pérez ([SkillsCast](https://skillsmatter.com/skillscasts/6371-scalable-continuous-deployment-with-maven) -- not viewable in US?; [blog post w/slides](https://www.fromfragiletoagile.com/2015/05/ljc-talk-scalable-continuous-deployment.html))
- "[A new way to do continuous delivery with Maven and Jenkins pipeline](A New Way to Do Continuous Delivery with Maven and Jenkins Pipeline)", Stephen Connolly

### Docker & Continuous Delivery

- [_Containerizing Continuous Delivery in Java_](https://proquest.safaribooksonline.com/book/programming/java/9781491986851/)

### Jenkins

- "[How to deploy Jenkins completely pre-configured: Automating Jenkins](https://blog.nimbleci.com/2016/10/11/how-to-deploy-jenkins-completely-pre-configured/)"
