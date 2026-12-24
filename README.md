# Java Enterprise Packaging with Apache Ant

**Java · Ant · WAR · EAR** — Restored engineering reference

## Purpose

A historical enterprise Java application demonstrating source compilation, staging web resources and assembling WAR and EAR artifacts for a compatible application server.

## Repository guide

| File or directory | What it contains |
| --- | --- |
| [`build.xml`](build.xml) | Ant compile and packaging targets |
| [`build.properties`](build.properties) | Build paths and artifact names |
| [`src`](src) | Java source |
| [`WebContent`](WebContent) | Web resources, deployment descriptors and bundled libraries |
| [`sonar-project.properties`](sonar-project.properties) | Legacy quality-scan settings |

## Getting started

Review `build.properties` and the bundled libraries before running with a compatible JDK and Apache Ant. `ant -projecthelp` lists targets; `ant` follows the prepare → compile → WAR → EAR dependency chain. Inspect the output directory specified by `dist.home`.

## Status and limitations

Target dependencies and duplicate WAR content corrected; XML parsing passed. The full build and deployment have not been tested. Historical bundled dependencies require review.

## Attribution

Restored public fork of [ant-enterprise-application](https://github.com/shivarajkonnur45/ant-enterprise-application). Original commit history, upstream contributors and any existing licenses remain intact. This documentation does not claim sole authorship or a production deployment.

[Engineering profile and repository directory](https://github.com/shivarajknr1997-hub)
