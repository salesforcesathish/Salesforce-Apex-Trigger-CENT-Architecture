# CenT Architecture

## Centralized Trigger Architecture for Salesforce Apex

CenT (Centralized Trigger) Architecture is a layered design pattern for
organizing Salesforce Apex triggers. It centralizes trigger execution
control, separates trigger-context handling from business logic, and
provides a consistent structure for implementing and maintaining
object-specific automation.

## Table of Contents

-   [Overview](#overview)
-   [Key Benefits](#key-benefits)
-   [Architecture at a Glance](#architecture-at-a-glance)
-   [Architecture Layers](#architecture-layers)
    -   [1. Central Control Layer](#1-central-control-layer)
    -   [2. Event Handler
        Layer](#2-event-handler-layer-object-and-trigger-specific)
    -   [3. Business Logic Layer](#3-business-logic-layer)
-   [Execution Flow](#execution-flow)
-   [Implementation Walkthrough](#implementation-walkthrough)
-   [Changing or Removing
    Functionality](#changing-or-removing-functionality)
-   [Built-in Execution Controls](#built-in-execution-controls)
-   [Development Guidelines](#development-guidelines)

## Overview

CenT is designed to address common challenges associated with Salesforce
triggers. It establishes a consistent structure for trigger execution
and encourages separation of concerns: triggers and event handlers
manage trigger context, while reusable business logic resides in
separate classes.

The architecture is organized into three layers:

1.  **Central Control Layer** --- shared execution control and
    trigger-handler framework.
2.  **Event Handler Layer** --- object-specific trigger, handler, and
    record-selection components.
3.  **Business Logic Layer** --- object-specific validation, field
    population, utilities, and requirement-specific logic.

## Key Benefits

-   Encourages Salesforce trigger best practices.
-   Promotes consistency across the org.
-   Uses object-oriented programming concepts.
-   Separates business logic from trigger context and supports reuse.
-   Provides an abstract view of the functionality implemented for each
    object.
-   Helps reduce unnecessary governor-limit consumption through
    organized execution and record selection.
-   Makes a growing codebase easier to maintain.
-   Provides a centralized point for controlling trigger and method
    execution.

## Architecture at a Glance

``` mermaid
flowchart TB
    subgraph C["Central Control Layer"]
        A["ApexExecutionController"]
        B["TriggerHandler (virtual base class)"]
        R["RecordSelector (interface)"]
        A --> B
        B --> R
    end

    subgraph E["Event Handler Layer — object-specific"]
        T["Object Trigger"]
        H["Object TriggerHandler"]
        S["Object RecordSelector"]
        T --> H
        H --> S
    end

    subgraph L["Business Logic Layer"]
        V["Object Validator"]
        F["Object FieldPopulator"]
        U["Object Utilities"]
        X["Requirement-specific business logic classes"]
    end

    A -. "controls execution" .-> T
    B -. "base behavior / event delegation" .-> H
    R -. "implemented by" .-> S
    H --> V
    H --> F
    H --> U
    H --> X
```

The diagram represents the three layers described in the developer
guide. Each object has its own trigger-specific components and business
logic classes, while the central control components are shared.

## Architecture Layers

### 1. Central Control Layer

This is the shared control point for triggers that use CenT. Trigger
execution is routed through this layer, making it suitable for common
behavior such as:

-   Enabling or skipping trigger execution.
-   Controlling recursion.
-   Controlling selected Apex method execution.
-   Applying common execution checks before event-specific logic runs.

The guide identifies three components in this layer.

#### `ApexExecutionController`

A utility class with static members for controlling Apex execution. It
supports programmatic control and configuration through custom metadata
named **Apex Execution Controller**.

The guide describes methods including:

-   `addSkip(...)`
-   `removeSkip(...)`
-   `removeAllSkip()`
-   `checkSkipExecution(...)`

Use the object API name to control an object's trigger. Use a method
identifier to control a particular method.

#### `TriggerHandler`

A virtual base class that validates whether the current trigger
execution should proceed and delegates to the appropriate event-handler
method in the object-specific handler.

Key methods:

-   `run()` --- calls `skipExecution()` and, if execution is allowed,
    delegates to the applicable event handler.
-   `skipExecution()` --- performs checks to determine whether execution
    should be skipped.

The base class exposes virtual event methods for trigger contexts, such
as before insert, before update, before delete, after insert, after
update, after delete, and after undelete. Object-specific handlers
override only the events they need.

#### `RecordSelector`

An interface that declares the methods required for object-specific
record selection. Each object's record-selector implementation supplies
its own selection logic.

### 2. Event Handler Layer (Object and Trigger Specific)

Create these components for each Salesforce object. This layer is
closely connected to trigger context, so it can access trigger context
variables. It should not contain the actual business logic.

#### `ObjectTrigger`

The actual Apex trigger. It declares the required trigger events and
delegates execution to the object-specific handler through the base
handler's `run()` method.

The guide's example uses this one-line entry point:

``` apex
new ContactTriggerHandler().run();
```

#### `ObjectTriggerHandler`

The object-specific handler extends the shared `TriggerHandler` base
class.

Responsibilities:

-   Override the event methods required by the object.
-   Receive control from `run()` based on the current trigger context.
-   Obtain the object's record selector through `getRecordSelector()`.
-   Make the selected record collections available to event methods.
-   Call the appropriate business logic classes.

The record-selection process occurs before the corresponding
event-specific handler method is invoked.

#### `ObjectRecordSelector`

The object-specific record selector implements the shared
`RecordSelector` interface. It centralizes straightforward
record-selection logic and can iterate over trigger-context records to
separate them into collections for different business requirements.

Keep simple, generic selection criteria here. When selection criteria
are complex or tightly tied to a particular business operation, the
guide recommends placing that logic in the relevant business logic class
instead.

### 3. Business Logic Layer

This layer contains the actual business requirements. Separating this
logic from trigger context improves reuse and maintainability. The
number of classes depends on the object's requirements.

Typical classes include:

  ------------------------------------------------------------------------
  Component                Responsibility          Common usage described
                                                   in the guide
  ------------------------ ----------------------- -----------------------
  `ObjectValidator`        Holds validation        Commonly called from
                           methods for the object. before-event handler
                                                   methods.

  `ObjectFieldPopulator`   Holds simple            Commonly called from
                           field-population        before-event handler
                           methods.                methods.

  `ObjectUtilities`        Holds relatively        Commonly called from
                           simple, reusable        after-event handler
                           methods.                methods.

  Requirement-specific     Implement distinct      Group related functions
  classes                  business functions.     and separate logically
                                                   distinct
                                                   responsibilities.
  ------------------------------------------------------------------------

Avoid allowing a general utilities class to become too large, as that
can create unnecessary dependencies across developers and functionality.

## Execution Flow

The developer guide illustrates the flow using creation of a Contact
record:

``` mermaid
sequenceDiagram
    participant T as ContactTrigger
    participant H as TriggerHandler / ContactTriggerHandler
    participant C as ApexExecutionController
    participant S as ContactRecordSelector
    participant B as Business Logic

    T->>H: run()
    H->>C: Check execution controls
    H->>H: skipExecution()
    alt Execution should be skipped
        H-->>T: Stop processing
    else Execution is allowed
        H->>S: getRecordSelector()
        S->>S: Select and segregate trigger records
        S-->>H: Selected record collections
        H->>B: Invoke event-specific business logic
        B-->>H: Complete processing
    end
```

In the guide's Contact example, the steps are:

1.  `ContactTrigger` invokes `run()` through `ContactTriggerHandler`.
2.  `run()` calls `skipExecution()` to validate the current execution.
3.  The execution checks determine whether processing should continue.
    The guide identifies checks for execution outside trigger context,
    programmatic skip settings, and user-specific custom-metadata
    settings.
4.  If execution is allowed, `getRecordSelector()` creates a
    `ContactRecordSelector`.
5.  The selector iterates through trigger-context Contacts and separates
    records into collections.
6.  The applicable event method, such as `onBeforeInsert()`, is invoked.
7.  The handler uses the selected collections to call the relevant
    business logic.

## Implementation Walkthrough

The guide uses a Contact trigger example with two requirements:

1.  When a Lead is converted into a Contact, populate:
    -   `Contact_Role__c` with `Billing`.
    -   `Primary_Contact__c` with `true`.
    -   `PrimaryBilling__c` with `true`.
2.  Validate that a Contact has at least one contact detail: Phone or
    Email.

> The example assumes a Contact field named `Con_Lead_Converted__c` is
> set to `true` when a Lead is converted.

### Step 1: Create the object-specific framework components

For Contact, create:

1.  `ContactRecordSelector`, implementing the `RecordSelector`
    interface.
2.  `ContactTriggerHandler`, extending the `TriggerHandler` base class.
3.  `ContactTrigger`, declaring the required trigger events and
    delegating to the handler.

Override only the events needed for the requirements. In the guide's
example, these are `onBeforeInsert()` and `onBeforeUpdate()`.

### Step 2: Add the Lead-conversion field-population logic

1.  Create a business logic method to populate the required Contact
    fields.
2.  Update `ContactRecordSelector` to identify Contacts where
    `Con_Lead_Converted__c` is `true`.
3.  Choose the applicable trigger event and call the business logic from
    `ContactTriggerHandler`.

The guide recommends reusing a generic method named
`populateFieldsOnBeforeInsertUpdate()` in `ContactFieldPopulator` for
common before-insert and before-update field-population requirements,
rather than creating a new method for every such requirement.

### Step 3: Add the Contact detail validation

1.  Create a business logic method to validate that a Contact has either
    Phone or Email.
2.  Call the method from the applicable event method in
    `ContactTriggerHandler`.
3.  For this requirement, the guide says a `RecordSelector` is not
    necessary: if every Contact passed to the validation method is
    checked, selection would add no meaningful filtering.

This illustrates that record selection is useful when it meaningfully
separates records for different processing, but it is not mandatory for
every business requirement.

## Changing or Removing Functionality

### Modifying existing logic

1.  Determine whether the change affects record-selection criteria or
    the core business logic.
2.  If selection criteria must change, update the relevant method in the
    object's `ObjectRecordSelector`.
3.  If the business behavior must change, locate and update the relevant
    method in the business logic class.

### Removing functionality

1.  Find the call to the business logic in the object's
    `ObjectTriggerHandler` and remove that call.
2.  If the removed call was the only consumer of variables populated by
    `ObjectRecordSelector`, remove those unused declarations and
    assignments.
3.  Remove the corresponding method from the business logic class.
4.  Remove references from the test classes as well.

## Built-in Execution Controls

CenT provides both programmatic and custom-metadata-based controls for
trigger and method execution.

### Programmatically skip an object's trigger

To skip a Contact trigger during a controlled operation, such as an
update from the Developer Console, another trigger, or a batch class,
call `ApexExecutionController.addSkip()` with the object's API name.

The skip remains in effect within the current execution context until it
is reset using:

-   `ApexExecutionController.removeSkip()`, or
-   `ApexExecutionController.removeAllSkip()`.

Pass the object's API name to add or remove an object-level skip.

### Programmatically skip a method

The guide also describes using `addSkip()` and `removeSkip()` with a
method identifier to control an individual Apex method.

For example, a process may need other Contact trigger logic to run while
skipping only the Contact validation method. Configure the skip using
that method's identifier rather than skipping the entire trigger.

### Configure skips with custom metadata

The custom metadata type is named **Apex Execution Controller**.

  -----------------------------------------------------------------------
  Field                               Purpose
  ----------------------------------- -----------------------------------
  `Name`                              API name of the object or Apex
                                      method whose execution is being
                                      configured.

  `Skip for All Users`                When selected, skips the specified
                                      object trigger or Apex method for
                                      all users.

  `Users to Skip`                     User IDs for whom the specified
                                      trigger or method should be
                                      skipped. The guide specifies
                                      semicolon- or comma-separated IDs.
  -----------------------------------------------------------------------

The guide gives two example use cases:

**Skip a Contact trigger for a data-load user**

Create an **Apex Execution Controller** metadata record for `Contact`
and specify the data-load user's ID in `Users to Skip`. This is intended
for scenarios such as large Contact data loads.

**Skip only Contact validation for an integration user**

Create a metadata record for the relevant Contact validation method
identifier and configure the integration user's ID in `Users to Skip`.
This allows other Contact trigger logic to continue running while the
selected validation method is skipped.

## Development Guidelines

Based on the architecture and walkthrough in the developer guide:

-   Keep trigger files focused on declaring events and delegating
    execution.
-   Keep trigger-context-dependent coordination in the object-specific
    handler.
-   Keep reusable business rules in business logic classes.
-   Use record selectors when they provide meaningful record
    segregation; do not add unnecessary selection layers.
-   Keep validation, field population, utilities, and
    requirement-specific logic organized by responsibility.
-   Override only the trigger events required by the object's
    functionality.
-   When removing functionality, also remove unused selector variables
    and related test-class references.
-   Use execution controls carefully and ensure skips are reset when
    programmatic control is used.

## Notes

This README is based on the supplied **CenT Architecture --- Developer
Guide**. It documents the architecture and examples described in that
guide. The source document references implementation examples and code
snippets that are not reproduced in full here; add the actual Apex
classes, tests, and org-specific setup instructions from your Salesforce
codebase when publishing this repository.
