# Iris — X11 Color Management Protocol

Iris is an extensible X11 protocol for describing image color semantics and coordinating color-managed presentation and display output.

The project is developed for XLibre, but the protocol is intended to be documented independently of the X server implementation. Its scope is deliberately broader than HDR: HDR is the first implementation focus, while the protocol architecture is intended to accommodate ordinary SDR color spaces and future color-management capabilities as well.

> **Status: early design / draft**
>
> This repository is being established as the home of the Iris protocol specification. The protocol model, request and reply layouts, object lifetimes, error behavior, and versioning policy are not yet frozen. Do not treat illustrative names or design notes as a stable wire ABI.

## Goals

Iris aims to provide protocol-level building blocks for color-aware X11 systems:

- Describe the color meaning of image content independently of the mechanism used to render it.
- Represent reusable image color descriptions, including common RGB color spaces and, where appropriate, ICC-based descriptions.
- Expose relevant color capabilities and characteristics of display outputs while reusing existing X11 output identities.
- Associate frame-specific color and HDR metadata with presentation of the corresponding frame.
- Allow the server, compositor, driver, and display hardware to cooperate without requiring the protocol to prescribe where every color transformation must execute.
- Evolve incrementally, so initial HDR support does not prevent later SDR and general color-management support.

Iris is not intended to mandate one rendering architecture. A color transformation may be performed by an application, compositor, server, GPU, or display hardware, provided the relevant color semantics and synchronization requirements are respected.

## Design areas

The protocol is expected to develop around three related areas.

### 1. Image color descriptions

An image description expresses what pixel values mean. Depending on the description type, this may include:

- color primaries and white point;
- transfer function;
- color-space and luminance characteristics;
- an ICC profile or a reference to profile data;
- additional representation information where needed by future RGB and YUV workflows.

Image descriptions should be reusable protocol objects rather than fields hard-wired into a single presentation request. This is important for applying the same color semantics to ordinary SDR content as well as HDR content.

The exact object model, supported description types, validation rules, and profile transport are still under design.

### 2. Output color capabilities

Iris may expose color-related capabilities and characteristics of display outputs, such as supported transfer functions, color spaces, and HDR-related capabilities.

Existing X11 output objects should remain the authoritative identities for outputs. In particular, Iris is expected to refer to RandR Output objects rather than introduce a parallel output enumeration and identity system.

The exact division of responsibility between Iris, RandR properties, and driver-specific facilities remains to be specified.

### 3. Frame color metadata and presentation

Some color information applies not merely to an image or surface, but to a particular frame being presented. HDR static metadata is the initial use case.

Frame-related operations are expected to integrate with the Present extension. This does not make Present a prerequisite for using Iris generally: image-description and output-capability functionality should be usable without Present. Only presentation-related operations require Present to be available.

The initial HDR work focuses on metadata associated with the final composed output frame, at the presentation/scanout boundary. This is distinct from describing the source color space of an individual window or pixmap.

The initial implementation direction has several important constraints:

- Metadata must be associated unambiguously with the corresponding presentation request and frame.
- Frame metadata must not be accidentally reused for a different frame.
- Metadata and the framebuffer change must reach KMS together through an atomic commit.
- The initial HDR scanout path is limited to the explicitly validated direct-flip case.
- A failed HDR validation or submission must not silently turn into an untagged SDR presentation.

The precise request encoding, metadata schema, error behavior, and object-lifetime rules remain open until the protocol design is reviewed and agreed.

## Relationship to existing X11 facilities

Iris complements existing X11 protocols and APIs rather than attempting to replace them wholesale.

- **Present** provides the presentation model. Iris presentation-specific operations build on it.
- **RandR** provides output and CRTC identities and configuration. Iris should reuse those identities for output-related information.
- **Xcms** provides client-side color conversion facilities. Iris addresses protocol-level color semantics and coordination that Xcms does not provide.
- **XVideo** and graphics APIs already cover parts of video and rendering workflows. Iris is intended to provide a more general color-description model over time.
- **DRM/KMS** is a lower-level display interface used by implementations. Iris is an X11 protocol and does not expose DRM object identifiers or kernel-specific enum values as its public ABI.

Iris does not require changes to the upstream `xorgproto` repository. This repository is the independent home of the Iris specification and its protocol definitions. An X server still uses `xorgproto` for the existing X11 protocols it implements; Iris-specific definitions are maintained and distributed separately.

## Scope of the first implementation

The first implementation milestone is HDR-oriented, not a complete color-management stack.

The initial focus is expected to include:

- querying Iris version and available capabilities;
- exposing the HDR-related output information needed by clients and compositors;
- attaching approved static HDR metadata to a specific Present operation;
- validating the association and lifetime of that metadata;
- integrating metadata submission with the atomic KMS scanout path.

Full ICC profile management, general-purpose color transforms, calibration workflows, 3D LUT control, and comprehensive YUV color-representation management are outside the initial milestone. The architecture should leave room for these capabilities without pretending they are already specified or implemented.

## Repository contents

The repository is intended to contain the normative protocol specification, public protocol headers, and the build/install metadata needed to consume those definitions independently of `xorgproto`.

The exact layout and packaging approach will be established as the protocol definitions are developed. Until then, the specification is the authority for protocol behavior; implementation notes and examples must not be mistaken for normative wire definitions.

## Compatibility and protocol stability

The X11 extension is currently named **`IRIS`**. This is the chosen project direction, not yet a guarantee that the public wire ABI has been finalized. Before the first stable release, the extension name must be checked for collisions and the protocol versioning and compatibility policy must be documented.

Once a wire-level interface is released, compatibility must be treated as a first-class requirement. Requests, replies, events, errors, enums, object lifetimes, and version negotiation need explicit specification before implementation is considered interoperable.

## Contributing and design principles

Protocol changes should be developed against the specification in this repository and reviewed for:

1. **Clear semantics** — define what color values and metadata mean, not merely how they are transported.
2. **Separation of concerns** — distinguish source image descriptions, output capabilities, and per-frame metadata.
3. **Reusable objects** — avoid coupling general color descriptions to Present-specific requests.
4. **Existing protocol integration** — reuse established X11 object identities and presentation mechanisms where appropriate.
5. **Implementation neutrality** — do not expose driver- or kernel-specific details as protocol ABI without a compelling reason.
6. **Safe failure behavior** — invalid, stale, or unsupported metadata must not result in ambiguous or silently incorrect presentation.
7. **Incremental evolution** — make HDR the first milestone while preserving a coherent path toward SDR and broader color management.

Until the specification explicitly marks an interface as stable, discuss proposed wire changes before relying on them in independent implementations.

## License

Files in this repository are available, at your option, under either the X11 License or the GNU Affero General Public License, version 3 or (at your option) any later version. See LICENSE and the SPDX identifiers in individual files.
