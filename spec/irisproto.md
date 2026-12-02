# IRIS — X11 Color Management Protocol

> **Status:** Initial specification skeleton; not a wire-ABI definition.

This document is the planned normative specification for the IRIS X11
extension. Sections marked **TBD** identify design work that must be completed
before the corresponding interface can be implemented interoperably. Names
and examples in this skeleton are descriptive only unless explicitly stated
otherwise.

## 1. Introduction

### 1.1. Purpose

Describe the purpose of IRIS and the color-management problems it addresses.

### 1.2. Scope

IRIS provides protocol facilities for:

- reusable descriptions of image color semantics;
- color-related capabilities and characteristics of display outputs;
- frame-specific color metadata associated with presentation.

The protocol is intended to support ordinary SDR and HDR content. HDR is the
first implementation milestone; it does not define the limits of the protocol.

### 1.3. Terminology

Define the terms image description, output, frame metadata, presentation,
client, resource, and other protocol-specific terms.

### 1.4. Conventions

This specification uses the key words **MUST**, **MUST NOT**, **REQUIRED**,
**SHOULD**, **SHOULD NOT**, and **MAY** as described by RFC 2119 and RFC 8174
when, and only when, they appear in all capitals.

## 2. Extension Overview

### 2.1. Extension Name

The currently selected X11 extension name is **IRIS**. Its final stability is
subject to a collision audit before the first stable release.

### 2.2. Extension Discovery

Describe discovery through the core X11 extension mechanism.

### 2.3. Version Negotiation

**TBD:** Define the version negotiation request, supported version behavior,
and compatibility rules. No request opcode or version number is assigned by
this skeleton.

### 2.4. Extension Dependencies

IRIS as a whole does not depend on Present. Only frame/presentation operations
require the Present extension. Output-related functionality uses RandR output
identities; the exact required RandR version and behavior are TBD.

## 3. Protocol Model

### 3.1. General Model

Describe the relationship between clients, the X server, reusable IRIS
resources, RandR outputs, and presentation operations.

### 3.2. Image Color Descriptions

Specify reusable resources that describe the meaning of image pixel values.

Topics to resolve:

- predefined RGB color spaces and transfer functions;
- chromaticities and white points;
- luminance-related parameters;
- ICC-based descriptions and profile transport;
- extensibility for additional image representations, including future YUV
  workflows;
- validation and canonical representation of each description type.

### 3.3. Output Color Capabilities

Specify how clients query color-related output characteristics and
capabilities.

IRIS reuses RandR Output XIDs as output identities. It does not create a
parallel output enumeration or identity namespace.

Topics to resolve:

- capability discovery and representation;
- supported color spaces and transfer functions;
- HDR-related output properties;
- distinction between supported, currently configured, and currently active
  output state;
- interaction with RandR changes and output hotplug.

### 3.4. Frame Color Metadata

Specify metadata that applies to a particular frame at the presentation
boundary rather than to an individual source image or window.

The initial use case is static HDR metadata describing the final composed
output frame. The protocol must define the association with the exact
presentation operation and prevent metadata from being reused for another
frame.

Topics to resolve:

- metadata schema and units;
- validation and unsupported-value behavior;
- association with a Present operation, including client, window, and Present
  serial scoping;
- one-shot versus persistent metadata semantics;
- consumption, cancellation, and cleanup rules;
- behavior when presentation fails.

### 3.5. Separation of Color Semantics

Specify the distinction between source image descriptions, output capabilities,
and frame-specific output metadata. Do not conflate source-image properties
with metadata describing the final composed frame.

## 4. Requests

This section will define each request's purpose, opcode allocation, request
length, fields, validation, reply, and errors.

### 4.1. General Requests

**TBD:** Version and capability discovery.

### 4.2. Image Description Requests

**TBD:** Creation, query, modification (if supported), and destruction of
image-description resources.

### 4.3. Output Requests

**TBD:** Querying output color capabilities and state using RandR Output XIDs.

### 4.4. Frame Metadata Requests

**TBD:** Associating frame metadata with a specific Present operation.

### 4.5. Request Encoding

Specify byte order, alignment, padding, variable-length data, and maximum
request sizes. Follow core X11 protocol encoding conventions.

## 5. Replies and Events

### 5.1. Replies

**TBD:** Define reply layouts, field meanings, and variable-length payloads.

### 5.2. Events

**TBD:** Determine whether asynchronous notifications are needed for output
capability/state changes or other IRIS state transitions. Reuse existing
RandR notifications where they already provide the required semantics.

### 5.3. Event Ordering

**TBD:** Define ordering and interaction with core X11 and Present events.

## 6. Errors and Validation

Define extension-specific errors, use of core X11 errors, and validation rules.

The specification must define behavior for at least:

- unknown or invalid resource identifiers;
- invalid enum values and malformed descriptions;
- unsupported capabilities or metadata;
- invalid output identifiers;
- stale, mismatched, or already-consumed frame associations;
- resource exhaustion and oversized profile or metadata payloads.

Failure must not produce ambiguous color interpretation. In particular,
frame-specific HDR metadata must not be silently discarded while presenting
the associated frame as though it were correctly tagged.

**TBD:** Exact error codes, precedence, and validation order.

## 7. Resource Model and Lifetimes

Specify resource ownership, client association, destruction, and cleanup when
a client disconnects.

For every resource type, define:

- who creates and owns it;
- whether it can be shared between clients;
- whether it is mutable;
- how references are held and released;
- what happens when the owning client disconnects;
- how pending presentation operations interact with resource destruction.

**TBD:** Exact resource types and lifetime rules.

## 8. Present Integration

This section specifies only the IRIS functionality that is intrinsically tied
to presentation. Other IRIS functionality remains usable without Present.

The initial frame-metadata design must ensure that metadata is associated
unambiguously with the corresponding Present request/frame and is applied at
the presentation boundary together with that frame. A failure to validate or
submit the metadata-bearing presentation must not silently degrade into an
untagged presentation.

**TBD:** Required Present version, request association, serial handling,
completion/idle behavior, cancellation, and error propagation.

## 9. Security and Resource Limits

Specify limits and validation for client-provided descriptions and profile
data, including allocation limits, integer-overflow protection, malformed
payload handling, and denial-of-service considerations.

**TBD:** Normative limits and implementation requirements.

## 10. Interoperability and Compatibility

Specify version compatibility, extension evolution, enum extensibility,
unknown-value handling, and rules for adding new description and metadata
types.

IRIS must remain independent of renderer, driver, and kernel-specific object
identifiers. In particular, DRM/KMS object IDs and driver-private enum values
are not part of the public IRIS ABI.

## 11. Relationship to Other Extensions

Describe interaction with:

- core X11 extension discovery and resource management;
- RandR output identities, configuration, and notifications;
- Present frame submission and completion;
- existing Xcms and XVideo facilities.

## 12. Initial Implementation Profile

Define the subset required for the first HDR-oriented implementation.

The initial profile is expected to cover output HDR capability discovery and
static metadata associated with a specific Present operation. Full ICC profile
management, general-purpose color transforms, calibration, 3D LUT control,
and comprehensive YUV color management are outside this initial profile.

**TBD:** Exact mandatory features, optional features, and conformance tests.

## 13. Wire Protocol Reference

This section will contain the final normative request, reply, event, and error
tables after the protocol model and encodings have been agreed.

No wire opcodes, event numbers, error numbers, resource types, or numeric
field encodings are assigned by this skeleton.

## 14. Revision History

Record specification revisions and the protocol changes introduced by each
revision.
