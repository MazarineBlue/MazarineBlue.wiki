* http://www.ecs.csun.edu/~rlingard/COMP684/Example2SoftArch.htm
* http://www.cs.helsinki.fi/group/os3/HP_arch_template_vers13_withexamples.pdf

# Introduction
- Write about the background of the Project

## Project context
MazarineBlue is an automation framework, containing an extendable interpreter written in Java. MazarineBlue reads a set of instructions from a source and performs the actions defined by extended modules.

## Purpose
This document provides a comprehensive architectural overview of the MazarineBlue framework. The intent is to show what significant decisions have been made and why certain options have been chosen.

## Remainder of this document
* [Stakeholders and concerns](#stakeholders-and-concerns)
  * [Developers](#developers)
  * [Users](#users)
  * [Maintainers](#maintainers)
* [Architectural requirements](#architectural-requirements)
  * [Overview of key objectives](#overview-of-key-objectives)
  * [Architectural use Cases](#architectural-use-cases)
  * [Stakeholders architectural requirements](#stakeholders-architectural-requirements)
  * [Constrains](#constraints)
  * [Non-functional requirements](#non-functional-requirements)
* [Architecture](#architecture)
  * [Relevant architectural patterns](#relevant-architectural-patterns)
  * [Architecture overview](#architecture-overview)
  * [Structural views](#structural-views)
  * [Behavioral views](#behavioral-views)
  * [Implementation issues](#implementation-issues)
* [Architecture analysis](#architecture-analysis)
  * [Scenario analysis](#scenario-analysis)
  * [Risks analysis](#risks-analysis)
* [Glossary](#glossary)
* [References](#references)

# Stakeholders and concerns
- Who are the stakeholders?
- What do these stakeholders want (concerns)?
- Do not include requirements!
## Developers
There are two groups of developers. First, the group of framework developers who want some additional feature. Second, the group of module developers who want some additional functionality. These modules can stand on their own or have a dependency on other modules.

From the perspective of the framework developers, the architecture must:
- Support concurrent access from multiple threads or ICDE applications running in different processes and/or on different machines;
- Be easy to document and clearly convey usage to modules developers.

From the perspective of the module developers, the framework must:
- Be easy and intuitive to learn;
- Be easy to comprehend and 

## Users
The list of users is incomplete, because there are many groups of users, as MazarineBlue is a very generic framework. First, the group of testers, who want to be able to use FitNesse and use MazarineBlue as a standalone.

From the perspective of the users, the API must:
- Be easy and intuitive to learn;
- Be easy to comprehend and modify code that uses the API.

## Maintainers


# Architectural requirements
## Overview of key objectives
The first objective of the MazarineBlue architecture is that it must be easily extended. This not only means that it must be easy to add new libraries of instructions, but also that it must be easy to alter the behavior of internal working of MazarineBlue. 

The second objective is the MazarineBlue architecture must be generic at its core. While MazarineBlue started within a testing environment 

## Architectural use Cases
## Stakeholders architectural requirements
## Constrains
## Non-functional requirements

# Requirements
## Functional requirements
* As an owner/framework developer, I want the core of the MazarineBlue framework to be generic in nature so that MazarineBlue can be used on multiple fronts.
* As an owner/framework developer, I want the core of the MazarineBlue framework to be easily extendable so that MazarineBlue can be used on multiple fronts.
* As a module developer, I want to be able to adjust the behavior of the interpreter so that I implement context depended or related instructions.
* As a module developer, I want to have tutorials on the key aspects of the MazarineBlue framework so that my learning curve is reduced.
* As an user, I want the instructions, provided by the modules, to be documented so that I can use them.
* As an user, I want to have tutorial on the usage of MazarineBlue so that my learning curve is reduced.

## Quality attributes
| Concern                                                   | Quality aspect | Description |
|-----------------------------------------------------------|----------------|-------------|
| Owner wants the MazarineBlue core to be generic in nature |
| Owner wants the MazarineBlue core to be easily extendable |
| Developers want to adjust the behavior of the interpreter |
| Developers want written tutorials                         |
| Users want the instructions to be documented              |
| Users want a written tutorial                             |

## Constraints

# Architecture
## Relevant architectural patterns

* Three-tier: Third party tools are clients
* Publish-subscribe: The middle tier contains a publish-subscribe capability.
* Layered: The middle tier employ layers internally to structure the design.

## Architecture overview
The architecture overview is shown below. The diagram shows how the user interacts with MazarineBlue and what plugins can be written for MazarineBlue.

You can write three kinds of plugins. The first is the relation between the Main component and any Runner component. At run-time, the Main component loads the information provided by the Runner components. The user interact with a Runner components either through the Main component or directly. The Runner components call the Engine components directly. The remaining two are the relations between the Engine, Feeds and Libraries components. The Engine components will first call the Feed component, using the information specified by the Runner component. The Feed component will provide events, which the Engine components fires though various links, until they reach the event-bus. At the event-bus, the events are passed to subscribers. One of the subscribers is the LibraryRegistry, which calls implemented Instruction that are in libraries. The Engine components contains a builtin library, which provides the `Import library` instruction, which is able to loads Library components into the LibraryRegistry. Libraries can communicate with each other by passing an event to the event-bus.

![Diagram of marketecture](images/marketecture.png)

## Structural views
### Runners
A typical runner will be available though the Main component, which will use the Plugins-Runners component. The FitnesseRunner does not, because it is loaded though the plugin system of FitNesse directly. The FitnesseRunner uses the ThreadRunner, because MazarineBlue needs to run in it own thread. All Runner components used the engine in order to run MazarineBlue. The Executor component is the gateway for the engine.

![Diagram of runners modules](images/modules-runners.png)

* Main: ....
* Runners-ConsoleRunner: start the application from a command user interface.
* Runners-FitnessePlugin: plugin to the [FitNesse](http://fitnesse.org/) test tool.
* Runners-ThreadRunner: start the application using a pipe interface.
* Runners-SwingRunner: start the application from a Swing user interface.
* Libraries-Fixture: loads POJO as a Library.

### Engine
The Engine-Main module provides a typical setup, it provides a executor with a builtin library and works using all other engine modules. The executor sets up a processor (EventDriven), and attaches a library registry (KeywordDriven) with a builtin library (Engine-Main), a variable store (VariableStore), a variable parser (VariableStore). The executor reads events from a Feed and publish them using the links. The behavior of the executor can be altered by adding or removing Links to or from the executor and the functionality of the executor can be expanded or reduces by adding or removing Links and Subscriber.

![Diagram of engine modules](images/modules-engine.png)

* Engine-EventDriven: a processor that reads events from a feed and publishing them to a chain of links, allowing to alter the behavior of the processor;
* Engine-EventNotifierLink: a link that uses the EventNotifier to publish events more efficient by reduce the number of links required;
* Engine-KeywordDriven: a subscriber that can register libraries and call instructions, when instruction line events are passed to it;
* Engine-Logger: logs the activity of the processor (EventDriven module) by implementing the Engine listeners;
* Engine-Main: provides the executor with a builtin library, using all engine components;
* Engine-VariableStore: provides the capability to use variables;
* EventNotifier: a message system wherein publishers and subscribers do not know each other, but can communicate with each other using events;
* FileSystem: an abstraction of the filesystem;
* Parser: a powerful parser module, including a variable parser, precedence climbing parser and expression builder.

The feeds and libraries plugins are described in the next two sections.

### Feeds
A typical feed will create `InstructionLineEvent` (KeywordDriven) and needs to be loaded at run-time, for which it needs to implement the `FeedPlugin` interface (Plugins-Feeds).

![Diagram of feeds modules](images/modules-feeds.png)

* Engine-EventDriven: a processor that reads events from a feed and publishing them to a chain of links, allowing to alter the behavior of the processor;
* Engine-KeywordDriven: a subscriber that can register libraries and call instructions, when instruction line events are passed to it;
* EventNotifier: a message system wherein publishers and subscribers do not know each other, but can communicate with each other using events;
* FileSystem: an abstraction of the filesystem.

### Libraries
All libraries need to implement the `Library` abstract class (KeywordDriven) and needs to implement the `LibraryPlugin` (Plugins-Libraries).

![Diagram of libraries modules](images/modules-libraries.png)

* Engine-EventDriven: a processor that reads events from a feed and publishing them to a chain of links, allowing to alter the behavior of the processor;
* Engine-KeywordDriven: a subscriber that can register libraries and call instructions, when instruction line events are passed to it;
* EventNotifier: a message system wherein publishers and subscribers do not know each other, but can communicate with each other using events;
* Toolkit: tools that be useful when implementing a library.

## Behavioral views
### Engine-EventDriven
When a feed is exeucted, a processor reads an event from the feed, publishes then to its subscribers and finally signals the feed that it is done processing the event. The processor passes an Invoker to events of the type InvokerEvent, so that they can manipulate the processor. If a subscriber consumes an event, then the processor will stop publishing the event to any remainding subscribers.

A concurrency problem arises then the stack of links is altered. This problem is solved by consuming the events, because this causes the stack to no longer be addressed.

![Sequence diagram of Engine-EventDriven module](images/seq-engine-eventdriven.png)
![Sequence diagram of XXX module](images/seq-xxx.png)


## Implementation issues

# Architecture analysis
## Scenario analysis
## Risks analysis

# Glossary
# References
