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

IRIS separates three questions that are related during rendering but have
different subjects and lifetimes:

1. **What do the source image samples mean?** An Image Description expresses
   the color interpretation of image content. It is reusable and independent
   of any particular output or presentation operation.
2. **What can the destination output support, and what state is active?**
   Output Color Capabilities are queried using the existing RandR Output XID.
   They describe the destination and do not identify or describe source
   content.
3. **What metadata applies to this particular presented frame?** Frame
   Metadata is associated with one Present operation and describes the final
   composed output frame at the presentation boundary.

The intended relationship is:

- A client creates an Image Description and, when the relevant association
  mechanism is specified, associates it with image storage such as a pixmap.
- The server and/or compositor can use that description when interpreting
  the source content. IRIS does not prescribe where color transforms execute.
- A client independently queries the relevant RandR Output XID to discover
  output capabilities and state.
- For a frame that requires output-frame metadata, the client attaches
  Frame Metadata to the exact Present operation. The server validates and
  consumes that one-shot association when processing the matching Present
  request.
- The presentation implementation combines the source content, output
  context, and frame-specific metadata as appropriate. The protocol does not
  imply that source metadata can be copied unchanged to the final frame.

Image Description and Output queries are not intrinsically tied to Present.
Only Frame Metadata attachment and other presentation-specific operations
require Present to be available.

This model describes protocol semantics, not a mandatory rendering pipeline.
It does not require the server, compositor, GPU, or display hardware to
perform a particular transformation, provided the implementation preserves
the declared color semantics and the presentation contract.

### 3.2. Image Color Descriptions

An Image Description is a reusable IRIS resource that defines the color
interpretation of image sample values. It describes source content; it does
not describe a display output or the final composed frame.

The design separates three layers that must not be conflated:

- **Pixel storage format** describes how samples are stored: component
  layout, channel order, bit depth, packing, and the presence and location of
  channels. These properties are already described by the X11 image/pixmap
  format and are not duplicated by an Image Description.
- **Image color encoding** describes what the stored color component values
  mean: colorimetry, transfer characteristics, and any code-value range
  needed to interpret those components.
- **Per-image auxiliary semantics** cover properties such as alpha
  association that may differ between two images using the same color
  encoding. They must not be accidentally made global properties of a
  reusable color description.

#### 3.2.1. Color Encoding Model

The initial general model is RGB-oriented. A complete RGB Image Description
has three independent semantic components:

1. **RGB colorimetry:** either a well-known predefined color-space identifier
   with fully specified semantics, or explicitly supplied red, green, and
   blue primary chromaticities plus a white-point chromaticity. The
   parameterized form uses one explicitly named chromaticity coordinate
   system (CIE 1931 xy is the candidate) and a defined reference observer.
   These values must be sufficient to derive the RGB-to-XYZ relationship
   without server defaults. The protocol must define precision, valid ranges,
   and treatment of degenerate or non-physical primary sets. Chromaticity
   defines color, not absolute luminance; the derived matrix uses a defined
   normalization for its white point, while the transfer-function luminance
   domain supplies the signal's light scale where one exists.
2. **Transfer characteristics:** a well-known transfer-function identifier
   or a parameterized function from a precisely specified family. Its
   definition includes the exact decoding operation, applicable standard
   and revision, required parameters, and the light domain of its output.
   It applies to encoded color components, not alpha. Where an external
   standard distinguishes an OETF, inverse OETF, EOTF, or OOTF, the
   description must identify exactly which operation it represents. Names
   such as "gamma" or "HDR" alone are insufficient.
3. **Component code range:** an explicit definition of how stored component
   code values map to the transfer function's input domain. This is distinct
   from pixmap bit depth, channel layout, and packing. The protocol defines
   Full Range and RGB Studio-Swing Restricted Range as follows:
   - For Full Range, an unsigned UNORM component of width `n` bits and
     integer code `c` maps to `x = c / (2^n - 1)`. RGB channels may have
     different widths in this mode.
   - Restricted Range is valid only for RGB with equal R, G, and B widths
     `n >= 8`. With `s = 2^(n - 8)`, nominal black is `16*s`, nominal
     white is `235*s`, and the transfer input is
     `x = (c - 16*s) / (219*s)`. Unequal widths or widths below 8 bits
     make this description invalid. YCbCr and chroma-range encodings are
     outside this RGB model.
   Range normalization is affine and does not clamp to nominal black or
   white. Thus Restricted Range may produce values below 0 or above 1.
   Transfer decoding defines their subsequent treatment:
   - Linear preserves the values.
   - sRGB uses the extended piecewise decoding function for all real inputs:
     `x <= 0.04045 ? x / 12.92 : ((x + 0.055) / 1.055)^2.4`.
   - PQ clamps the normalized input to [0, 1] immediately before the
     ST 2084 EOTF; superblack maps to 0 cd/m² and superwhite to 10,000 cd/m².
   - Any future transfer function must define out-of-[0,1] behavior before
     it can be used with Restricted Range. Undefined combinations are
     rejected, not silently clamped or reinterpreted.
   The range applies only to RGB color components. Alpha is independent and
   uses its own full representable UNORM range. A server must not infer the
   RGB range from output state or an implementation default.

These three components describe different aspects of the source encoding:
colorimetry defines the relationship between RGB components and tristimulus
values; the transfer function defines how encoded component values are
decoded and what light domain results; and the code range defines how stored
values enter that decoding function. They must not be conflated or inferred
from pixmap storage layout.

The transfer-function output domain must be explicit:

- **Relative-light:** decoding produces linear component values on a
  normalized scale relative to the encoding's reference white. sRGB is an
  example. The reference white's chromaticity is part of colorimetry, but
  its mapping to a physical display luminance is a rendering decision. That
  mapping is supplied by rendering policy, not stored as a per-image
  luminance multiplier in the Image Description; the same relative-light
  encoding therefore remains independent of session and output luminance
  policy.
  An Image Description must not imply that sRGB white has one universal
  luminance in cd/m².
- **Absolute display-referred:** SMPTE ST 2084 (PQ) defines an EOTF whose
  decoded values represent absolute display luminance in cd/m². Its defined
  signal range represents luminance from 0 to 10,000 cd/m². The PQ transfer
  function supplies this absolute scale; no additional reference-white
  multiplier is applied. RGB primaries and white point remain separate
  colorimetry parameters.
- **Scene-referred:** for the ITU-R BT.2100 HLG system, the inverse OETF maps
  the non-linear signal to relative scene-linear component values. This is
  the source-decoding operation described by an Image Description; it does
  not by itself specify display luminance. The subsequent OOTF maps
  scene-linear light to display-linear light and depends on display and
  viewing conditions. In the BT.2100 reference model these include nominal
  display peak luminance and system gamma. They are not intrinsic
  properties of the source Pixmap and must not be stored as per-image HLG
  decoding parameters.

The compositor or other rendering stage applies the appropriate display
rendering policy using the relevant output and viewing context. An HLG Image
Description identifies the HLG inverse-OETF source-decoding semantics; it
does not prescribe a display OOTF or its system gamma. IRIS must not invent
defaults for that later stage. Any future protocol control over rendering
intent or OOTF parameters must be designed separately from Image Description.

The light domain is part of the transfer-function definition, not an
independent generic scale that clients or servers may multiply onto any
decoded result. In particular, relative-light, absolute display-referred,
and scene-referred values are not interchangeable. The protocol must not
infer a source luminance scale from the target output's white level or peak
luminance, nor infer output rendering parameters from the source encoding.

A source Image Description must not acquire mastering-display or content-light
metadata as a substitute for these semantics; metadata for the final composed
frame belongs to Frame Metadata. Output Color Capabilities describe the
output's supported and active state, but do not change the source meaning of
an Image Description.

The model must be able to represent common SDR RGB encodings as well as HDR
encodings. Candidate transfer characteristics include linear light, sRGB,
standardized power-law/parametric SDR curves, SMPTE ST 2084 (PQ), and
Hybrid Log-Gamma (HLG). This list is a design checklist, not an assigned
wire enum or a commitment that all candidates are required in the first
profile. The exact definitions, parameterization, and interoperability
requirements remain to be specified.
#### 3.2.2. Alpha and Storage Separation

An Image Description defines color-channel interpretation, not pixel storage
layout. It does not declare the pixmap depth, channel masks, component order,
or whether an alpha channel physically exists.

Alpha association is also not inherently a property of the color space:
the same RGB encoding can be used by images with no alpha, straight alpha,
or premultiplied alpha. If IRIS needs to expose alpha interpretation, it
must do so as a separate property of the image-storage association (or of a
separate image-view object), rather than making otherwise identical Image
Descriptions distinct solely because of alpha handling. The protocol must
define the mathematical domain in which premultiplication occurs; it must
not leave implementations to guess whether encoded or linear-light RGB
samples are premultiplied.

The initial storage association target is a Pixmap resource. A Pixmap has at
most one active IRIS image association at a time. The association is a pair
of Pixel Format and Image Description resources: the former defines how
stored pixel values yield components, and the latter defines the color
encoding of those components. The association does not change the Pixmap's
existing X11 storage format or turn either resource into a property of the
final composed frame.

A core X11 Pixmap does not have a Visual. Its protocol identity and storage
description provide a drawable depth, while Visuals are separate screen-level
objects associated with depths; a Window, unlike a Pixmap, has a Visual.
Consequently, a Pixmap's depth alone does not necessarily identify how its
pixel values are divided into RGB components. In particular, IRIS must not
silently infer a Visual from the root window, the default Visual, or the
window to which a Pixmap may later be presented. Nor may it assume that all
Visuals of a given depth have identical component masks.

The Pixmap's IRIS image association therefore needs an explicit,
well-defined **Pixel Format** in addition to the Image Description. The
Pixel Format identifies how stored pixel values yield the color components
to which the Image Description applies; it is not itself colorimetry or a
transfer function. The target Window's Visual must not be
used implicitly: Present validates Pixmap/Window depth compatibility, not
Visual identity, and a Pixmap can be presented to a same-depth Window with a
different Visual.

Where an existing X11 format identity fully describes component extraction,
IRIS should reference it rather than duplicate it. A core Visual can describe
the component bit fields of supported TrueColor formats. Other core Visual
classes are not interchangeable with TrueColor: indexed and DirectColor
interpretation may depend on colormap state, so they cannot be treated as
fixed RGB bit-field layouts without additional semantics. An X Render
PictFormat can describe its Render component layout, including alpha, but
its direct format is still expressed as integer component widths and masks;
it does not describe floating-point component encodings such as FP16.

Consequently, neither a core Visual nor a Render PictFormat is a universal
pixel-interpretation mechanism. The protocol must allow an IRIS-defined
**Pixel Format** description or resource for component layouts that existing
X11 format identities cannot express, including potential floating-point RGB
formats. This is a separate layer from both the Pixmap's storage layout and
the Image Description:

- The Pixmap's X11 storage layout continues to determine drawable depth,
  bits per pixel, scanline padding, and the server's storage organization.
- The Pixel Format determines how bits within each pixel yield logical
  components, including component positions and numeric representation
  (for example, normalized integer or IEEE 754 binary16), and whether an
  alpha component is present.
- The Image Description determines the colorimetry, transfer characteristics,
  and component code-range semantics of the resulting color components.

A Pixel Format definition must not duplicate the Image Description's
colorimetry or transfer characteristics, nor replace X11's drawable and
scanline storage rules. Existing Visual or PictFormat identities should be
referenced when they fully express the required component mapping. The initial model uses an immutable, reusable **Pixel Format resource** with
its own X11 resource identifier. This avoids repeating component-layout
descriptors for every Pixmap and gives the format an explicit lifetime. A
Pixel Format is independent of an Image Description: the same component
layout may be used with different color encodings, and one color encoding may
be used with multiple compatible component layouts.

A Pixel Format definition may either reference an existing X11 format
identity that fully expresses the required component mapping (a supported
core Visual or Render PictFormat), or provide an IRIS-defined component
layout for formats those identities cannot express. The latter is required
for formats such as floating-point RGB or RGBA using IEEE 754 binary16
components. A reference to a Visual or PictFormat remains subject to that
identity's screen and depth constraints; an IRIS-defined layout must likewise
be validated against the Pixmap's screen and depth when associated.

The Pixel Format describes logical component extraction and numeric
representation, not the physical byte order of the server's Pixmap storage.
Its component bit positions refer to the logical per-pixel value, not byte
offsets into a CPU pointer. X11 image byte order describes client image data;
bitmap bit order applies to bitmap data. Neither alone describes a DDX's
internal Pixmap backing storage. The Xserver/DDX implementation must provide
the mapping from the logical pixel value to its actual backing storage. This
mapping must not be inferred from the target Window's Visual. Alpha presence
is part of the component layout, but alpha association and the mathematical
domain of premultiplication remain separate properties and are not defined
by the Pixel Format itself.

The exact predefined format registry, explicit component-layout schema,
supported numeric types, screen/depth compatibility rules, and validation
errors remain TBD.

The association is explicit and replaceable. A Pixmap without an association
is untagged under IRIS; the server must not silently assign sRGB, the current
output encoding, or another implementation default. Setting a new association
replaces the previous one as one atomic server-side state change. If validation
of the new association fails, the previous association remains unchanged. A
separate detach operation removes the association and returns the Pixmap to
the untagged state. A query operation reports the complete association, including both the
Pixel Format and Image Description XIDs, or an explicit untagged result.

The association is a property of the Pixmap resource, not of an individual
window that happens to display it. If the same Pixmap is used in more than one
place, the same Image Description applies to each use. Clients needing
different color interpretations for the same underlying pixel storage must
use distinct Pixmap resources or a future explicitly defined image-view
object.

#### 3.2.3. Resource Semantics

An Image Description is created as a typed X11 resource and can be referenced
by more than one image-bearing resource. Once created, it is immutable.
Changing its meaning requires creating a new description and changing the
relevant image-storage association. This avoids races in which a client
changes a description while the server or compositor is using it for queued
work.

The association between the reusable resources and image storage is a
separate relationship from either resource. In the initial model it is a
single replaceable pair on a Pixmap. Absence of this pair means that no IRIS
source-color semantics have been supplied; it must not be interpreted as
implicit HDR metadata or as a claim that the content uses a particular named
RGB space. The association holds an internal reference to both resources.

An Image Description is not a substitute for Frame Metadata. In particular,
mastering-display or content-light metadata for a final composed frame must
not be stored as properties of an individual source pixmap. Such metadata
belongs to the separate, one-shot Frame Metadata association.

Topics still to resolve include the exact Image Description variants,
predefined-space and transfer-function registries, transfer-function
parameterization, numeric precision, code-range semantics, alpha association,
the Pixel Format registry and explicit-layout schema, supported Visual/Render
format classes, colormap-dependent format semantics, cross-client resource
sharing, and the exact request encodings and error definitions for Pixmap
association operations.


#### 3.2.4. Description Variants

The initial protocol model should distinguish complete predefined encodings
from explicitly parameterized RGB encodings:

- A **predefined encoding** refers to one registered definition whose
  colorimetry, transfer characteristics (including their light domain), and
  component code range are fixed together. A client cannot override
  individual parts of a predefined entry. Registry identifiers must retain
  their meaning across compatible protocol revisions.
- A **parameterized RGB encoding** supplies the complete set of values
  required by Section 3.2.1: RGB colorimetry, a fully identified transfer
  function with all required parameters and an explicit light domain, and a
  component code range. No separate generic luminance multiplier is implied;
  any scale intrinsic to a transfer function is part of that function's
  definition. Storage layout and alpha association remain separate, as
  described in Section 3.2.2. Omitting a required encoding value must be an
  error; the server must not fill it from the current output, desktop profile,
  or implementation-specific defaults.
- An **ICC-based or profile-backed encoding** may be added as a distinct
  variant in a later profile. It must define profile transport, size limits,
  validation, and profile lifetime explicitly; it must not be represented as
  an underspecified RGB encoding with hidden server-side profile state.
- Other component models, including YCbCr, may be added as distinct typed
  variants. They must define their own component interpretation, matrix or
  conversion model, range, chroma sampling/siting, and transfer semantics.
  They must not be forced into the RGB parameter set or inferred solely from
  a pixmap's storage layout.

There is no "unspecified" Image Description variant. Content for which no
Image Description is associated remains untagged under IRIS; it is not
silently assigned a predefined encoding. The exact initial registry contents,
variant identifiers, extensibility rules, and error behavior remain TBD.

#### 3.2.5. Pixel Format Resource Model

A Pixel Format is a normal client-created, immutable X11 resource. It defines
only the mapping from a logical pixel value to component values. It does not
carry colorimetry, transfer characteristics, component code-range semantics,
or alpha association. Its definition is complete at creation and cannot be
modified; clients create a new Pixel Format when they need a different
component layout or numeric representation.

The resource may identify an existing core TrueColor Visual or direct Render
PictFormat, or contain an IRIS-defined component layout. Existing X11
identities are preferred when they express the required layout without loss.
An explicit IRIS layout is used when existing identities are insufficient,
including floating-point component representations. The format's
compatibility with a particular Pixmap is checked when the association is
set, not inferred from the Window that later presents the Pixmap.

The proposed explicit RGB layout consists of component entries. Each entry
identifies a logical component role (red, green, blue, or alpha), a numeric
representation, and a bit offset within the logical per-pixel value.
Normalized unsigned integer entries also supply a bit width; IEEE 754
binary16 entries have a fixed width of 16 bits. The initial RGB model
requires exactly one red, green, and blue component and permits at most one
alpha component. Component fields must not overlap, and each field must fit
within the Pixmap's bits-per-pixel value. Unused bits may remain. The initial
model does not define signed integer, packed-float, or mixed component
representations. Exact numeric enum values and wire encoding remain TBD.

Bit offsets are numbered from the least significant bit of the logical
per-pixel value. They are not byte offsets into CPU memory. The server's
image byte order describes X11 image data; bitmap bit order applies to bitmap
data. Neither is a component format or a complete description of a DDX's
internal storage. The server and DDX must implement the mapping from the
logical pixel value to their backing storage. The Pixel Format resource must
not expose driver-specific storage details as a portable ABI.

The format's compatibility with a particular Pixmap is checked against the
Pixmap's actual screen, depth, and bits-per-pixel when the association is set.
It is not inferred from the Window that later presents the Pixmap.

A Pixmap's IRIS image association is a pair consisting of one Pixel Format
and one Image Description. The Pixel Format extracts the components; the
Image Description gives the color meaning of the extracted color components.
The pair is replaced or detached atomically. A Pixmap without the pair is
untagged under IRIS. Alpha association, if later exposed, is separate from
both reusable resources and belongs to the image-storage association or a
future image-view object.

**Current Xserver implementation constraint:** the current server does not
provide a general path for Pixmaps with more than 32 bits per pixel. In
[dix/dispatch.c](https://github.com/X11Libre/xserver/blob/366434b94001037a44f598a2fe084e2be297d524/dix/dispatch.c),
the scanline-padding lookup indexes a 33-entry table directly by bits per
pixel; its defined mappings cover only 1, 4, 8, 16, 24, and 32 bpp. The
resulting `PixmapWidthPaddingInfo` is separately indexed by drawable depth.
The common XFree86 setup in
[xf86Init.c](https://github.com/X11Libre/xserver/blob/366434b94001037a44f598a2fe084e2be297d524/hw/xfree86/common/xf86Init.c)
advertises the usual depth-24 and depth-32 formats at 32 bpp.

Adding 48- or 64-bpp entries to that lookup would therefore be insufficient.
Depth and bits per pixel are distinct: increasing storage bpp while retaining
a core depth of at most 32 does not make the additional component bits part
of the core X11 pixel value or its 32-bit GC plane mask.

There is an important per-Pixmap detail: `DrawableRec` contains a
`bitsPerPixel` field, and DRI3 passes the requested bpp to the DDX import
callback. DRI3's buffer-export reply also reports
`pixmap->drawable.bitsPerPixel`. A DDX can therefore represent an imported
Pixmap with a per-Pixmap storage bpp different from the normal format for its
depth. This is not the same as changing the server's ordinary Pixmap format.
The existing fb implementation reads this per-Pixmap field through
`fbGetDrawable()`, but its `FbBits` storage unit is 32-bit `CARD32`;
its generic pixel/ROP implementation is not a 48- or 64-bit component
pipeline and cannot be used as a fallback for such a Pixmap.

The accelerated path has separate format constraints. glamor selects a
`formats[33]` entry by Pixmap depth and currently configures conventional
integer formats through 30/32-bit depths; its transfer path uses the
corresponding Pixman format. The current `glamor_format_for_pixmap()`
selects `formats[pixmap->drawable.depth]`, without considering the
per-Pixmap `bitsPerPixel` or an IRIS Pixel Format. Thus a depth-32 / bpp-64
Pixmap would currently be assigned the ordinary depth-32 glamor format for
sampling, rendering, and transfers. Its DMA-BUF import also maps DRM format
from depth rather than the supplied bpp.

The window-attribute path has another explicit gap:
`glamor_fixup_window_pixmap()` detects when a window's background or border
Pixmap has a different bpp from the Window drawable. If the Pixmap has an
FBO, the current code logs that the conversion is unimplemented; without an
FBO it reaches a fatal fallback path. This is specifically a background /
border-pixmap limitation, not proof about the separate window backing-pixmap
path. That backing-pixmap and redirected-window path still needs its own
audit. In either case, a server-side color-transform/compositor path needs
explicit FP16 source-format handling and a defined conversion into the
compositor's destination format; direct scanout support alone does not solve
composited presentation.

DRI3's import requests carry bits per pixel, and the DRI3 screen callback
receives both depth and bpp. This is an extension point, not general server
support: the DDX callback must create and import the Pixmap. The current
[`drm_format_for_depth()`](https://github.com/X11Libre/xserver/blob/366434b94001037a44f598a2fe084e2be297d524/Xext/dri3/dri3.c)
mapping accepts only 16, 24, 30, and 32 bpp. The current glamor DRI3 import
callbacks create a normal Pixmap from depth and select the DRM FourCC from
depth alone, ignoring the supplied bpp in that selection. They also leave
the Pixmap's default `drawable.bitsPerPixel` unchanged. The modifier query
uses the depth/bpp pair through the limited DRI3 mapping. Thus merely
sending bpp=64 in a DRI3 request cannot import an FP16 buffer through the
current glamor path.

DRI3's buffer-import and modifier-query requests identify the storage format
through the `depth`/`bpp` pair; they do not carry an arbitrary DRM FourCC.
The DDX therefore selects one DRM format for a given pair. Standard DRI3
cannot distinguish, for example, two different 64-bpp FP16 channel orders
with the same X11 depth. Supporting multiple such layouts would require an
additional format-selection mechanism, not just a more permissive bpp check.

A possible first implementation profile, if we retain the existing DRI3 FD
transport, is to define one canonical 64-bpp FP16 storage format and map the
(depth 32, bpp 64) pair to it. Linux DRM defines formats such as
`DRM_FORMAT_ABGR16161616F` (four binary16 components in RGBA memory order)
and `DRM_FORMAT_XRGB16161616F` (three binary16 color components plus an
unused field). The choice has consequences for alpha semantics and must be
made explicitly; this is a candidate, not a protocol commitment. The
alternative is an IRIS-specific import path that selects a Pixel Format or
DRM format while reusing the existing DRI3 FD transport.

There is a further distinction between a special imported Pixmap and the
server's ordinary core Pixmap format. The server's
`PixmapWidthPaddingInfo` has one scanline-layout entry per depth, derived
from the server-wide pixmap formats; it is not a per-Pixmap layout registry.
Core `PutImage` and `GetImage` calculate their ZPixmap wire stride with
`PixmapBytePad(width, depth)`, so they use that depth's server-wide format
rather than a special imported Pixmap's storage bpp. Core GC plane masks are
also limited to the X11 pixel depth and cannot independently address all 64
storage bits. A special FP16 Pixmap therefore cannot silently behave like an
ordinary depth-32 drawable for all core image and GC operations. The initial
implementation must either reject operations whose semantics cannot be
preserved, or define explicit conversion/operation semantics for them.

There is no existing generic per-Pixmap capability check in
`dixLookupDrawable()`: it validates the resource class, drawable type, and
requested access, but does not inspect a Pixmap's storage format. The common
`VALIDATE_DRAWABLE_AND_GC` macro uses that lookup for many core GC requests,
while image requests and extension requests have additional lookup and
validation paths. A private marker on the Pixmap alone therefore does not
make unsupported requests fail safely. The implementation needs a deliberate
DIX-level guard or another enforceable drawable policy, with coverage audited
across core drawing, image, SHM, Render, Composite, and extension entry points.
Present currently looks up a normal Pixmap resource and checks only Window /
Pixmap depth equality; any IRIS-specific acceptance and format validation
must be added without weakening ordinary Present validation.

How the server enforces that restriction across core and extension requests
is an implementation question that must be resolved before claiming this
path is complete.

Present itself checks Pixmap and Window depth equality, not whether the DDX
can interpret or scan out the Pixmap's storage. The modesetting driver's
page-flip path subsequently checks the imported GBM format and its support
on the active CRTCs. This allows format-specific scanout decisions, but does
not supply the missing image interpretation or rendering path.

The non-flip Present path is another critical boundary. The generic
`present_copy_region()` implementation creates a core GC and invokes
`CopyArea` from the presented Pixmap to the target Window drawable. If the
Window is Composite-redirected, that drawable resolves to the Composite
backing Pixmap. This is a pixel-value copy, not a color-managed conversion:
it does not consult the source Pixmap's IRIS association or transform its
declared encoding. A depth-32 / bpp-64 source cannot safely use this path as
an ordinary depth-32 source. Present's copy fallback must become IRIS-aware
(or explicitly reject that source); silently allowing generic `CopyArea`
would misinterpret the FP16 storage.

Composite's current `compNewPixmap()` allocates the redirected backing
Pixmap through `CreatePixmap()` using only the Window depth and the normal
screen format. It then installs that Pixmap as the backing store for the
Window. Consequently, even if Present gains an FP16-aware copy into this
backing Pixmap, the standard Composite consumer still receives the normal
screen format. Converting FP16 into an ordinary 8-bit-per-component backing
store would discard HDR precision and extended-range values before the
compositor can use them.

The design must therefore define how a redirected Window exposes HDR content
to a compositor without that loss. Candidates include an IRIS-aware
Composite backing-Pixmap allocation path whose format is selected from
Window/Visual semantics, or a separate compositor-facing IRIS image resource
with explicit lifetime and damage/synchronization semantics. Merely adding
a Pixel Format to an arbitrary client Pixmap does not establish this
connection. A new Visual type alone would not change the current
depth-indexed `CreatePixmap()` allocation; Xserver needs an explicit mapping
from the Window's selected visual/IRIS semantics to the backing storage
contract. The exact model remains open and must be designed before freezing
the client-visible window model.

The current Xserver implementation makes the distinction more specific.
At the audited Xserver revision
[`366434b94001037a44f598a2fe084e2be297d524`](https://github.com/X11Libre/xserver/commit/366434b94001037a44f598a2fe084e2be297d524):

- `VisualRec` contains the Visual ID, class, `bitsPerRGBValue`, colormap
  information, and RGB masks/offsets. It has no component numeric-type field
  and no storage-bpp field. Its RGB masks/offsets describe the core integer
  pixel-value model; they cannot describe three or four IEEE-754 binary16
  components in a 48- or 64-bit pixel.
- `dixCreateWindow()` selects the Window drawable's `bitsPerPixel` from the
  parent when the depth is unchanged, and otherwise from the server-wide
  depth format. The selected Visual does not select a different storage bpp.
  `WindowOptRec` stores the Visual ID separately from the drawable depth/bpp.
- There is one useful but narrower Visual hook in Render:
  `PictureWindowFormat()` resolves a Window's Render format from its depth
  and Visual. The current default-format builder derives bpp from depth and
  constructs packed integer Pixman formats from the Visual masks/offsets;
  its direct-format path supports only the existing packed component layouts.
  This does not provide an FP16 Render format or change the backing Pixmap's
  storage.
- The generic `CreatePixmapProcPtr` receives screen, width, height, depth,
  and usage hint, but no Window or Visual. Composite's `compNewPixmap()`
  calls this hook with only the Window depth. A Visual-specific backing
  format therefore requires an explicit IRIS-aware allocation/selection path;
  it cannot emerge from the existing generic Pixmap callback.

There is an additional Window-lifetime constraint. In the current Composite
implementation, `compCreateWindow()` initially assigns an ordinary child
Window the same backing Pixmap as its parent. A private per-Window backing
Pixmap is allocated only when Composite redirection is activated. Therefore,
a special Visual does not even imply that the Window has a separate Pixmap
whose storage could be selected. An IRIS Window storage class would need to
define how such a Window obtains an independent backing image (including
whether IRIS forces an internal redirection), and how that image is eventually
composed or presented to its parent/output. Merely teaching
`compNewPixmap()` to allocate FP16 storage would cover redirected windows
only; it would not cover the normal unredirected Window path.

The core drawing and image protocols impose further constraints on this
Window model:

- A core GC carries integer pixel values and a 32-bit `planemask`:
  `GCRec` stores `fgPixel`, `bgPixel`, and `planemask` as
  `unsigned int`. The `VALIDATE_DRAWABLE_AND_GC` path checks only drawable
  lookup, GC/drawable depth, and screen before dispatching the operation
  through `GCOps`. It does not check the Pixmap's storage format or any IRIS
  association. A DDX-specific operation could add conversion, but there is no
  generic rule that maps core integer GC values or raster operations to
  IEEE-754 component storage.
- `CopyArea` checks that source and destination are on the same screen and
  have equal depth. It does not compare bits-per-pixel, Pixel Format, or Image
  Description. The operation is a pixel-value copy, not a color conversion.
  An IRIS-aware path must either preserve the source pixel representation
  (which requires compatible source and destination formats/semantics),
  perform a defined conversion, or reject incompatible copies. The existing
  depth check alone is insufficient for FP16-backed drawables.
- `CopyPlane` selects a bit plane within the X11 drawable depth. It has no
  defined interpretation as selecting a channel or bit in a floating-point
  component layout.
- Core `PutImage` and `GetImage` use the core ZPixmap/XYPixmap wire model.
  ZPixmap scanline size is calculated with `PixmapBytePad(width, depth)`,
  and XYPixmap exposes logical depth bit planes. Neither request describes
  arbitrary binary16 component fields or a 48/64-bpp FP16 storage layout.
  MIT-SHM image requests have corresponding image-operation paths and need
  the same explicit policy; they must not bypass any IRIS restrictions.
- Render's `CreatePicture` accepts a server-defined `PictFormat` whose
  depth must equal the drawable depth. The current `PictFormatRec` direct
  description consists of component masks and offsets, without a component
  numeric-type field. The default format builder derives packed integer
  formats from Visual masks and currently adds the conventional 16- and
  32-bpp formats. Thus the standard Render format description cannot tell a
  client that a 16-bit component is IEEE-754 binary16 rather than a
  normalized integer. Adding an internal Pixman format alone would not make
  that distinction part of the Render protocol's advertised format model.

The initial Window contract must therefore explicitly choose one of two
approaches: define and implement conversions for each supported legacy
operation, or restrict operations on IRIS FP16-backed Windows to a documented
safe subset and reject the rest. In particular, do not silently accept
ordinary core image uploads/downloads, arbitrary GC raster operations,
`CopyPlane`, or Render operations merely because the Window and request
depths match. This policy must cover core DIX and extension entry points,
including MIT-SHM, and must be enforced before reaching a generic DDX/fb/glamor
operation. The exact allowed subset remains open; this is an implementation
and compatibility decision, not an assumption of the current X11 semantics.

A new core Visual can still be useful as a Window-level discriminator for an
IRIS-defined rendering profile, provided IRIS defines how that Visual is
associated with the required Pixel Format and Image Description. It must not
be treated as a self-describing FP16 storage format. The server must separately
select and allocate compatible backing storage, provide a Render/compositor
path that understands it, and define the behavior of legacy core drawing and
image requests. This distinction preserves the option of a Visual-based
client-facing model without assuming that core Visual masks or the existing
Render format machinery can represent FP16.

Consequently, RGB binary16 (48 bits per pixel) and RGBA binary16 (64 bits
per pixel) cannot be enabled merely by adding an IRIS Pixel Format resource
or by advertising a larger bpp for an ordinary core Pixmap. A viable
implementation needs an explicit end-to-end storage contract across DIX,
core image and GC operations (including defined behavior for operations that
cannot preserve all component bits), the fb fallback, glamor/Pixman, DRI3
format negotiation and import/export, Present copy and flip paths, Composite
redirection, and the DDX/KMS scanout path. It may require an IRIS-aware
image/buffer path rather than treating FP16 as just another conventional
core Pixmap format. This is a current Xserver implementation constraint,
not a permanent restriction on the IRIS color model; the protocol must not
assume a particular solution before that path is designed.

#### 3.2.6. Window Eligibility and Compositor-Facing Surfaces

An IRIS-capable Visual is a proposed capability marker for Windows that may
use IRIS-managed image content. It does not define the storage format,
component mapping, alpha representation, or color encoding of that content.
IRIS does not add a new core Visual class or change the meaning of an existing
Visual. Whether this marker is needed, and how its immutable per-screen
attributes are queried, remain open design questions.

The Pixmap's Pixel Format and Image Description association remains the
authoritative description of its samples. It is not inherited from the Window
and is not replaced by the Window's Visual. A Window using an eligible Visual
may present an IRIS-associated Pixmap when the Visual and screen capabilities
permit that Pixel Format. An untagged Pixmap remains untagged; the Visual
alone must not cause the server to infer a color encoding or HDR semantics
for it. Ordinary Windows and ordinary Pixmaps retain their existing core
behavior.

Present continues to identify submitted content through its existing
PresentPixmap request. When that request is accepted, the server snapshots
the Pixmap's complete IRIS association along with the content reference. The
association describes the source samples of that Pixmap. Frame Metadata,
when supplied, remains a separate one-shot value associated with the exact
Present Window and serial; it describes the final frame at the presentation
boundary and must not be inferred from the source Pixmap's Image Description.

**Architectural decision: compositor-facing content uses a separate IRIS
Surface; the core Composite backing-Pixmap contract remains unchanged.**
CompositeNameWindowPixmap continues to name a core Pixmap with the Window's
ordinary X11 depth and Pixmap semantics. It must not silently return a
non-core FP16 allocation, claim that a 64-bpp buffer is an ordinary core
Pixmap, or down-convert IRIS content merely to satisfy the legacy interface.
Composite continues to provide the Window hierarchy, redirection, geometry,
stacking, clipping, and Damage behavior defined by its existing protocol.

An IRIS Surface is a compositor-facing content interface associated with a
Window, not a core Drawable or Pixmap. It exposes immutable content
generations. Each generation describes the actual samples it exposes,
including its Pixel Format, Image Description, dimensions, storage planes,
and synchronization requirements. A generation may refer directly to
submitted Pixmap storage when its format and synchronization are suitable,
or to a server-produced buffer when conversion or another implementation
step is required. If samples are changed, the generation's Pixel Format and
Image Description must describe the resulting samples, not the original
source by assumption. The compositor continues to use Composite for
ordinary Window relationships and geometry.

A published generation is a stable snapshot. Replacing it with a newer
generation does not invalidate a generation already acquired by a consumer.
The server retains the storage and metadata references needed by each
acquired generation until that consumer releases it or its use is otherwise
completed or cancelled. Destroying a Window, invalidating a client-visible
identifier, or publishing a replacement must not require waiting for all
consumers before invalidation; internal references protect already acquired
work. Numeric identifier reuse, if any identifier is assigned by the eventual
protocol, must not redirect an existing generation or consumer to a new
object.

**Owner-approved v1 handoff architecture (wire ABI not frozen).** The
approved architecture uses a two-phase handoff carried by IRIS, without
changing the existing Composite or Present wire protocols:

1. A `BufferReady` notification announces an immutable generation and
   carries no file descriptors. It may be delivered as an X Generic Event
   so the full screen/window/epoch/generation identity is not truncated.
2. The compositor issues `AcquireBuffer` for that exact generation. A
   successful reply carries the buffer descriptor, DMA-BUF object FDs, and
   one producer-fence FD. The generation becomes leased only when the
   descriptor-bearing reply has been successfully published.
3. After its final GPU read, the compositor issues `ReleaseBuffer` for the
   acquired lease and supplies a release-fence FD. If it submitted no GPU
   read, it must send an explicit `NO_USE` release with no FD. Missing
   release is never interpreted as completion. The preferred identity
   proposal below uses an opaque lease token so release remains possible
   after the context or Window XID has been invalidated.

The descriptor describes the actual exported storage: FourCC, modifier,
dimensions, plane count, and per-plane object index, stride, and offset.
Plane count and DMA-BUF object count are distinct; multiple planes may refer
to one object. FD numbers are process-local transport handles, never values
encoded in the ordinary X request payload.

The generation identity must include the owning client connection epoch,
screen, Window, and a monotonically increasing generation number. Generation
numbers are not reused within an epoch. A new compositor connection or
renegotiation receives a new epoch, so delayed events or releases cannot
refer to a later generation. The preferred Context resource makes the context incarnation implicit; the
wire-visible representation of generation identity remains open.

**Logical and physical lifetimes are distinct.** A logical content generation
identifies one immutable transformed image at a particular source sequence,
size, and color-description revision. A physical buffer is an exportable
allocation that may outlive that generation and may be reused for a later
generation only after all consumer leases have been safely released. The
server must not write into a published or leased physical buffer. A newer
source update may supersede an unacquired generation, but an acquired
generation remains valid until its matching release or safe quarantine.

**Synchronization contract.** The producer fence covers all writes to the
exported buffer and must be waited before compositor sampling. The consumer
release fence covers every GPU queue/context that read the buffer. The server
must import that fence and queue a GPU-side wait in the same ordered context
or queue that will perform later writes before making the allocation reusable.
A successful release result means that this ordering was established; it
does not mean the GPU is already idle. If either fence direction cannot be
verified end-to-end, the handoff is unsupported for that screen. Do not
silently substitute implicit synchronization or a blocking CPU wait.

A generation is not reusable merely because its XID or Window has been
invalidated, its client disconnected, or a timeout elapsed. A disconnect
invalidates the old connection epoch and stops new publication, but
outstanding leases remain quarantined until a safe backend completion or
destruction path is established. Failed or partial FD publication must close
all FDs still owned by the sender and must not create a lease that the
compositor could not have acquired.

**FD transport compatibility.** FD passing follows the existing Xtrans/DIX
connection-level FIFO semantics used by DRI3, including the established
`SetReqFds()`, `ReadFdFromClient()`, and `WriteFdToClient()` patterns.
IRIS does not define a second HDR-specific FD framing protocol, alter generic
Xtrans/DIX behavior, or make DRI3 Pixmap resources or libdrm a generic DIX
dependency. A transport without verified FD passing must report the
compositor handoff unsupported; it must not send a descriptor without its
FDs.

**Compositor Context identity and ownership model.** The owner has approved
that context creation and acquisition of the compositor claim are one atomic
operation. The owner also states the intended Xinerama model: a logical
Xinerama screen should behave as one large screen. Detailed Xinerama server
plumbing is deferred. The owner has additionally approved the v1 two-phase
handoff architecture: Context, Surface, Generation, Lease, and physical-buffer
lifetimes are separate; generations are announced without FDs, acquired
explicitly with a producer fence, and released with a consumer fence or
explicit NO_USE. Disconnect and failed synchronization quarantine outstanding
allocations. This approval does not freeze request names, opcodes, events,
wire layouts, error values, or descriptor encoding. The exact wire ABI remains
subject to a separate protocol review. See
metux/wormhole-0 decision
decisions/2026-12-09--iris-two-phase-buffer-handoff-v1-architecture.md.

Use a client-owned **Compositor Context resource** as the public authority
handle, but do not create a separate public XID for each Surface or content
generation.

- Creating a context binds it to exactly one logical X screen and atomically
  claims the compositor role for that screen. Resource allocation, internal
  context initialization, and claim acquisition form one transaction: if
  any step fails, no context XID or claim is left behind. At most one active
  context may own a logical screen. Under Xinerama, the intended public model
  is one context for the unified logical screen, not one context per physical
  head; RandR outputs remain the individual output identities. A client
  spanning genuinely separate X screens creates one context per screen.
- The context is a normal client-owned X11 resource. Its XID is the handle
  used by requests to subscribe to Windows and acquire announced generations.
  The server-side context records the owning client connection and a
  non-reusable internal incarnation/epoch; the XID alone is never treated as
  a durable identity.
- A Surface is server-managed state associated with a Window while that
  Window is subscribed through a context. It is not independently allocated,
  named, queried, or destroyed by a client-visible Surface XID. This avoids a
  second resource namespace for an object whose existence and authority are
  already determined by the context, Window, and Composite redirect state.
- One context may subscribe to multiple Windows on its screen. The
  subscription is keyed internally by the context incarnation and the
  Window's lifetime, not just its numeric XID. The initial authorization
  candidate remains that the context owner must also own the Window's
  Composite manual-redirection registration.
- Each context allocates a strictly increasing 64-bit generation number
  across all its subscriptions. It is never reset when a Window is
  unsubscribed, destroyed, or recreated, and is never reused within that
  context incarnation. A notification carries the context XID, Window XID,
  and generation number; the server resolves them only while the matching
  context incarnation and Window subscription remain active.
- A successful acquire returns a separate opaque 64-bit lease token. Release
  identifies the acquired lease by this token, rather than requiring the
  context or Window resource to remain valid. Tokens are unique within the
  connection epoch and are never reused during it. This permits an already
  acquired generation to be released after context destruction or Window
  teardown without keeping their public XIDs valid.
- Destroying the context or losing its owning connection immediately
  invalidates the context XID, releases the screen claim, prevents new
  subscriptions/acquires/publications, and revokes unacquired generations.
  Already acquired leases retain their generation, storage, and metadata
  references until ReleaseBuffer establishes safe completion. If the client
  disconnects before release, those leases are quarantined until the backend
  proves completion or safely destroys the underlying allocation. The screen
  claim may be granted to a new context without waiting for old leases to
  drain; old lease records remain independently owned and cannot publish or
  acquire new content.
- Unsubscribing or losing Composite manual redirection revokes that Window's
  Surface and all unacquired generations. Acquired leases remain valid under
  the same lease-token rule. Destroying/recreating a Window with the same XID
  creates a new Window lifetime and cannot alias the old subscription or
  generation.
- Context creation, claim acquisition, subscription, and revocation are
  serialized by the server. The create-and-claim operation commits the
  resource and screen ownership together; the server must not expose either
  half of the operation if the other half fails. Destroying the context
  releases the screen claim immediately, independently of outstanding old
  leases; no separate claim-release request is currently proposed.

This proposal deliberately separates three identities: the context resource
is the public authority/ownership handle; the generation number identifies
one immutable content snapshot; the lease token identifies one consumer's
right to use that snapshot. It also separates public XID invalidation from
internal generation and physical-allocation reclamation. Exact request
semantics, error precedence, generation exhaustion behavior, and the precise
Xinerama/PanoramiX server mapping remain TBD.

**Provisional per-Window authorization and Composite lifecycle.** The
approved atomic Context create operation establishes exclusive compositor
ownership of one logical X screen. It does not by itself authorize access to
every Window on that screen. The preferred v1 rule is that the Context owner
must also be the client that currently owns Composite manual redirection for
each subscribed Window. IRIS must not create or change Composite redirection
as a side effect of subscription.

The check must identify the owner of the actual per-Window
`CompositeRedirectManual` registration. It must not infer ownership merely
from the Window being redirected, from `CompWindowRec.update`, or from the
presence of any Composite client record: automatic redirection and manual
redirection have different authority semantics. A manual
`CompositeRedirectSubwindows` request is also valid authority for each
currently redirected child, because Composite creates per-child redirection
registrations for the requesting client; newly added/reparented children
receive corresponding registrations through Composite's subwindow lifecycle.
The check therefore concerns the child's effective per-Window manual
registration owner, regardless of whether it originated from
`CompositeRedirectWindow` or `CompositeRedirectSubwindows`.

The subscription is revoked when that manual registration is removed,
including explicit unredirect, destruction of the owning Composite resource,
client disconnect, or reparenting that changes/removes the effective manual
redirect owner. Reparenting must be evaluated after Composite has completed
its old-parent removal and new-parent registration: if the same Context owner
still holds the resulting per-Window manual registration, the subscription
may remain; otherwise it is revoked. Window destruction also revokes the
subscription. Revocation
must stop new generation publication and acquisition immediately and discard
unacquired generations. It must not invalidate an already acquired lease:
the acquired generation retains its storage and metadata references until
safe release or quarantine. Revocation must be ordered before Composite
restores or replaces the Window's redirected backing Pixmap, so IRIS cannot
continue sampling a source whose redirection ownership has ended. The cleanup
path must be idempotent because Context destruction and Composite resource
cleanup can occur in either order during client teardown.

**Viewability and geometry transitions (provisional).** Composite only
provides a usable named Window Pixmap while the Window is viewable; its
unrealize path can restore the parent Pixmap and discard the redirected
backing Pixmap even while the manual-redirection registration still exists.
Therefore loss of viewability should suspend publication, not by itself
transfer or revoke the compositor's manual-redirection authority. While
suspended, revoke unacquired generations and stop source sampling; already
acquired output-buffer leases remain valid. When the Window becomes viewable
again and Composite has established its redirected backing Pixmap, publish a
fresh full-content generation before resuming normal updates.

A resize or other geometry change must produce a new immutable generation
with the new dimensions. The server must never resize or write into a buffer
that has already been published or leased. Old acquired generations remain
valid at their original dimensions until released; old unacquired generations
may be superseded. The exact event ordering and whether every geometry change
requires a full transform remain TBD.

This likely requires a narrow internal Composite lifecycle/owner-query
interface: one operation to verify the manual redirect owner for a Window,
and a notification when that per-Window manual registration is removed.
It must not expose Composite private structures as public ABI or add an
IRIS dependency to generic Composite behavior. The exact helper/callback
mechanism, PanoramiX/Xinerama implementation mapping, and error mapping
remain design work. The `_NET_WM_CM_Sn` selection may help compositor
discovery but is not server authorization.

The initial buffer-production candidate is a full-window transform into a
fresh private destination for each published generation. Damage/Present
updates may be coalesced before a transform begins; partial destination
updates and copy-forward are deferred until immutable-generation and release
handling are proven. Which source changes trigger generations in the initial
profile remains open; Present-driven publication is the leading candidate,
not an approved requirement.

**Provisional generation production and update triggers (not a frozen
implementation contract).** A Surface generation represents the complete
Window content snapshot at one server-ordered source revision. The initial
generation is a full-content transform produced after subscription has
succeeded, the Window is viewable, and Composite has established its
redirected backing Pixmap. No partial or uninitialized contents may be
published as the initial generation.

For subsequent updates, the baseline change detector should be a server-side
Damage registration on the Window, rather than treating Present requests as
the authoritative content-change stream. The Damage implementation associates
a Window registration with its current backing Pixmap and moves that
registration when the Window's pixmap is replaced. Its report-after-operation
mode can notify IRIS after the drawing operation has been submitted. The
callback should only accumulate damage and schedule work; it must not perform
a potentially expensive color transform in the middle of the drawing
operation. Multiple damage reports received before a transform starts should
be unioned/coalesced into one pending update.

The initial listener should use a reporting level whose repeat-notification
semantics are explicit. In particular, `DamageReportNonEmpty` calls its
callback only when the accumulated Damage region transitions from empty to
non-empty; it does not automatically re-arm after the callback. If this level
is used for the IRIS dirty hint, the callback must record the dirty state and
call `DamageEmpty()` before returning, so subsequent drawing operations can
trigger another notification. Alternatively, use `DamageReportRawRegion`
and manage the accumulation entirely in IRIS. Do not use
`DamageReportNonEmpty` without clearing its accumulated region, or updates
after the first notification can be silently coalesced forever and never
schedule a new generation.

The Xserver Damage implementation documents Window Damage as including
damage to child Windows (it revalidates descendant GCs when a Window listener
is registered). Consequently, a Window-level listener may conservatively
schedule a parent Surface refresh when only a child changed. This is a
false-positive invalidation, not a reason to include child pixels in the
parent Surface. The initial full-transform profile can tolerate the extra
work; a later optimization may use backing-Pixmap-level tracking with a
carefully maintained registration across `SetWindowPixmap` changes.



The Damage notification is a dirty indication, not a GPU-completion fence and
not proof that every possible writer has reported its changes. Before reading
the source, the producer must establish ordering after all writes belonging
to the selected source revision. If those writes and the transform do not
share a correctly ordered GPU queue, an explicit synchronization or a
private source snapshot is required. The producer must also prevent later
writes from racing with the source read. The destination generation is always
a fresh private allocation; it is never an in-place update of a published or
leased buffer. A transform is publishable only after its writes are complete
and its producer synchronization is available.

The current Xserver/glamor implementation illustrates why a generic
"flush" must not be mistaken for completion: `glamor_block_handler()`
calls `glamor_flush()`, which issues `glFlush()`; the X Sync fence wrapper
also flushes pending GL work before triggering the underlying X Sync fence.
Neither operation by itself waits for GPU completion.

There is, however, an existing asynchronous completion primitive for
glamor's own EGL/GL command stream: `glamor_egl_flush_fence_fd()` creates an
EGL native fence (`EGL_ANDROID_native_fence_sync` plus
`EGL_KHR_fence_sync`), flushes the GL stream so the fence is submitted, and
exports a `sync_file` FD. The FD signals when the preceding GL work completes.
The modesetting Present implementation already uses this helper for fenced
copies; if the helper is unavailable or fails, that caller falls back to
blocking `glamor_finish()`/`glFinish()`. This demonstrates a usable
non-blocking producer-fence mechanism for work ordered in glamor's own
context, but it does not prove that writes submitted through another GL
context, a client's DRI3 queue, a video engine, or a driver-private path are
ordered before that context's fence. Those producers need an explicit
imported/acquire dependency or another backend-proven ordering guarantee.

DRI3's current syncobj path provides timeline-point checks and sync-file
import/export through backend-provided `dri3_syncobj` operations, and
Present's synchronized request consumes those operations. This is useful
evidence that the existing stack has explicit synchronization machinery on
some drivers, but it is a DRI3-specific resource/API and is not universally
available. IRIS must not make a DRI3 XID or Present request a prerequisite for
Surface synchronization. A future implementation should use a narrow
server-internal backend synchronization capability: same-context/queue
ordering plus an exported native fence may cover glamor-originated work;
cross-queue or external writes require an explicit fence that the backend can
wait/import or chain into the transform. If neither can be established, the
affected Surface path is unsupported.

An EGL import path is available on implementations that expose
`EGL_ANDROID_native_fence_sync`: an incoming `sync_file` FD can be supplied
to `eglCreateSyncKHR()` as `EGL_SYNC_NATIVE_FENCE_FD_ANDROID`. EGL takes
ownership of that FD. To order subsequent work in glamor's current EGL client
API context without blocking the calling thread, the implementation also
needs `eglWaitSyncKHR()` from `EGL_KHR_wait_sync` (or the corresponding EGL
1.5 core operation), and the bound client API must support server-side waits.
This is a candidate way to import a producer dependency into the transform
queue, not an existing IRIS facility: the audited Xserver code currently
exports glamor native fences but has no corresponding native-fence import
and wait path. EGL permits the server-side wait to be implemented either by
the CPU or by GPU hardware, so this API does not guarantee a hardware-only
non-blocking wait. A client-side wait would block the X server thread and is
not the default strategy.

Importing an acquire fence orders the transform after the producer work
represented by that fence; it does not, by itself, stop later producer work
from modifying the same backing storage while the transform reads it. A
correct immutable snapshot therefore needs both sides of the ordering
contract: all writes belonging to the selected source revision must precede
the snapshot read, and later writes must not modify that storage until the
snapshot read has completed (or the source must already be an immutable
version). A single producer-completion fence establishes only the first
condition. Buffer references alone do not prevent concurrent writes.

Linux dma-buf sync-file export/import is a possible building block for
implicit-sync interoperation: exporting with `DMA_BUF_SYNC_READ` captures
the current writer dependencies, while importing a read fence with
`DMA_BUF_SYNC_READ` makes subsequent implicitly synchronized writers wait
for that read fence. However, the export/import sequence is not atomic; the
kernel documentation explicitly requires userspace serialization against
concurrent submissions when using this pattern. It therefore cannot be
assumed to provide a race-free snapshot boundary for arbitrary X11 clients
or explicit-sync producers. The backend must prove the required serialization
for the actual producer path, or treat that Surface path as unsupported.

There is also a potential writable-alias path in the current Xserver
implementation that prevents assuming the redirected Window backing Pixmap
is exclusively written by the server. `CompositeNameWindowPixmap` checks
that the Window is viewable and Composite-redirected, then creates a Pixmap
resource referring to the current `GetWindowPixmap()`; it does not check
that the requesting client owns the Composite manual-redirection
registration. This matches the Composite protocol semantics: the Window need
only be redirected by any client, not specifically by the naming client. The
normal XACE resource-creation check still applies, but there is no built-in
redirect-owner restriction in this path.

The modesetting DRI2 implementation returns `GetWindowPixmap()` as the
`DRI2BufferFrontLeft` backing Pixmap for Window drawables, and returns a
drawable Pixmap itself for Pixmap drawables. DRI2's drawable validation
accepts both Windows and Pixmaps. Its GetBuffers reply suppresses the real
FrontLeft buffer only when the drawable is a Window; it does not suppress it
for a Pixmap drawable. Consequently, a client that names a redirected
Window's backing Pixmap can potentially reach that same storage through the
DRI2 Pixmap-drawable path as a direct-rendering FrontLeft buffer. This is a
concrete path to audit across drivers, not proof that every DRI2 driver
supports or reports every such write through Damage.

The DRI3 `BufferFromPixmap` request is another exposure path: it accepts a
client-owned Pixmap resource with write access, calls the screen's
`dri3_fd_from_pixmap` hook, and sends the resulting storage FD to the client.
A Composite-named Pixmap is such a client-owned resource. Where the DDX
supports this export, the client can therefore retain a handle to the same
backing storage independently of the Pixmap XID. Actual GPU write use depends
on the imported format, modifiers, API, and driver, but the server cannot
treat the exported FD as read-only or revoke it by invalidating the XID.

The Context owner's Composite-redirection authority therefore does not imply
exclusive write ownership of the source Pixmap. The initial IRIS profile
must not assume that the source remains stable during a snapshot or that
Damage observes every write through an externally exposed alias. It must
either establish and enforce the required write exclusion/serialization
(including aliases or buffer exports created before subscription), or
integrate a proven synchronization and dirty-reporting path for those
writers. If neither is possible, that source path is unsupported. Pixmap
references protect lifetime, not content against concurrent writes.

**Candidate direct-writer exclusion strategy (not decided or wire-frozen).**
Protection and exposure tracking must attach to the backing Pixmap/storage
object, not merely to its XID or one resource alias. The policy must
distinguish server-mediated X drawing from direct-rendering handles. Ordinary
core drawing and Render operations through a named Pixmap alias are executed
by the server; where their Damage notifications and backend queue ordering
are proven, they can remain supported as source updates. A blanket ban on
every `DixWriteAccess` lookup would unnecessarily break these operations.

The existing XACE resource-access hook is useful for access control, but its
timing matters. DIX calls `XaceHookResourceAccess()` before returning a
resource lookup. The callback manager invokes every registered callback, and
`AddCallback()` prepends new callbacks, so callbacks run in reverse
registration order. IRIS cannot assume it runs after every Security/SELinux
callback: any callback registered later than IRIS can still deny the access
after IRIS has seen it. An XACE callback that records `DixWriteAccess`
therefore records a write-capable attempt, not necessarily a granted access.
A sticky attempt bit is safe but can reject a subscription unnecessarily.
If exact granted-access accounting is required, prefer a narrow DIX
post-XACE-success observer or producer-specific notification after successful
export/use. An enforcement callback must set a failure status without ever
clearing a failure set by another callback.

The direct producer paths found so far require producer-specific handling:
- DRI3 `BufferFromPixmap` looks up the Pixmap with `DixWriteAccess` before
  exporting the storage FD. The client can retain that FD beyond XID
  destruction. Record a sticky exposure when the export succeeds and reject
  new exports while the Pixmap is an active IRIS source.
- DRI2 `GetBuffers` looks up a drawable with
  `DixReadAccess | DixWriteAccess`. For Pixmap drawables its reply can expose
  the real `FrontLeft` buffer; for Window drawables it deliberately omits
  that buffer. Record exposure only when the returned buffers include
  `FrontLeft` for a Pixmap drawable, and reject that exposure while protected.
  Do not block unrelated server-side `DRI2CopyRegion` operations merely
  because they also write to a drawable.
- GLX's DRI2 loader calls `DRI2GetBuffers()` directly. It suppresses
  `FrontLeft` for Window drawables, but not for Pixmap drawables. A GLX
  Pixmap used as a draw target can therefore expose the backing storage to a
  direct renderer. `DoCreateGLXPixmap()` uses `DixAddAccess`, but creation
  alone is not write exposure because GLX texture-from-pixmap can be
  read-only. The GLX MakeCurrent path resolves draw and read drawables
  separately through `__glXGetDrawable()`; a narrow check at the draw-role
  call site should mark the Pixmap as potentially writable and reject that
  use while protected. Read-only GLX texture-source use can remain available.
  A prior GLX draw-target use must leave sticky exposure state even after
  context and XID destruction.

Render Pictures retain their underlying `pDrawable`, but Render destination
operations are server-mediated: they look up the destination Picture with
`DixWriteAccess`, then execute the Render operation through the server.
The Damage layer wraps Composite/Glyphs, while unwrapped Render primitives
must use the explicit fb/EXA damage paths described below. They need not be
treated as direct exports, but must be included in the Damage/queue audit.
The same applies to core GC drawing and server-side DRI2 copies into a named
Pixmap alias. Any driver-private path that bypasses these wrappers is
unsupported until it provides equivalent dirty reporting and synchronization.

The Single Composite naming path explicitly calls
`XaceHookResourceAccess(..., DixCreateAccess)` before adding its
`X11_RESTYPE_PIXMAP` alias. The PanoramiX path is different: it creates
per-screen `X11_RESTYPE_PIXMAP` resources with `AddResource()` and then
adds an outer `XRT_PIXMAP` resource containing a `PanoramiXRes`; it does not
call the Single helper's XACE create hook. Protection/exposure tracking must
therefore be associated with each underlying Pixmap pointer and cover the
per-screen resource lookups performed by PanoramiX request handlers, not just
the outer logical XID. No PanoramiX-aware DRI2/DRI3 direct-buffer path was
found; do not assume the outer `XRT_PIXMAP` wrapper is an ordinary Pixmap
drawable.

The PanoramiX alias path is not a reason to enable legacy multi-screen
Xinerama for the initial IRIS profile. In current Xserver master,
`DRI2ExtensionInit()`, `dri3_extension_init()`, and
`present_extension_init()` all return without registering their extensions
when `PanoramiXIsEnabled()`; the Xorg DRI initializer also refuses direct
rendering. The multi-screen `xf86RandR12Init()` path returns without
initializing RandR when PanoramiX is enabled (the one-screen case instead
disables PanoramiX). Thus actual legacy PanoramiX mode conflicts with the
requirement to retain individually addressable RandR outputs and removes the
normal DRI2/DRI3/Present direct-rendering paths. Do not equate IRIS's
single-logical-screen model with enabling the PanoramiX extension. The
intended initial model should be one ordinary X `ScreenRec` with its RandR
outputs, leaving PanoramiX disabled; actual PanoramiX multi-screen support
remains a separate, deferred integration problem.

A pre-existing alias used only for reads need not by itself block
subscription. Subscription must fail or remain unsupported if a direct
writable FD/buffer export or GLX draw-target use already escaped. While the
Surface is active, reject new direct-writable exports/targets; continue to
allow server-mediated writes only on backends whose Damage and queue-ordering
contracts are proven. On backing-Pixmap replacement, apply the same checks to
the new source before publication. The old Pixmap must remain tracked until
all in-flight source reads complete. This candidate still needs a complete
audit of other direct exporters, cached GLX/vendor resources, and DDX-specific
writers. It is not an approved implementation decision.

The standard redirected-Window rendering paths are more constrained than
the named-Pixmap alias path above. The DRI2 protocol reply deliberately omits
the real FrontLeft buffer for Window drawables, and `DRI2CanFlip()` rejects
a Window whose current backing Pixmap differs from the root Pixmap; a
manually redirected Window therefore does not use the ordinary DRI2
front-buffer/flip path. The GLX DRI2 loader also calls `DRI2GetBuffers()`
directly, but independently applies the same FrontLeft suppression for
Window drawables. DRI3 Present similarly rejects a flip when the Window's
current Pixmap is neither the screen Pixmap nor Present's own flip Pixmap.
These redirected-Window paths consequently copy client-rendered buffers into
the Window backing Pixmap through server-side drawing operations (such as
CopyArea), rather than handing the backing Pixmap directly to the client.

This does not make Pixmap aliases safe: DRI2 and the GLX DRI2 loader expose
FrontLeft for Pixmap drawables, and DRI3 BufferFromPixmap can export the
underlying storage. Those remain the concrete direct-writer routes to audit
and exclude. For glamor, server-side Window operations are expected to be
ordered on glamor's screen context and reported through Damage; this still
needs a complete audit of all DDX, non-glamor acceleration, video, and
internal drawing paths.

**Provisional source-revision boundary: private snapshot copy.** A Damage
notification is a dirty signal, not a completion fence and not itself the
source-revision boundary. Once a dirty update is scheduled, IRIS should copy
the current backing Pixmap into a fresh private snapshot Pixmap before
starting the color transform. The snapshot-copy operation's position in the
source-writer command order defines the revision boundary; the transform
must consume the private snapshot, never the live mutable Window backing
Pixmap.

When all source writes and the snapshot copy use the same ordered queue, the
queue provides both sides of the boundary: writes submitted before the copy
are observed by it, and later writes are ordered after the copy has read the
source. A synchronous software copy similarly completes before the server
processes later requests. If a DDX writes through another asynchronous engine
or queue, the backend must establish the equivalent two-sided serialization:
prior writes complete before the snapshot read, and later writes cannot
overlap that read. A one-way acquire fence is insufficient. If the backend
cannot establish this, that source path is unsupported.

Damage callbacks should only accumulate dirty state and schedule/coalesce
snapshot work. The IRIS listener must set `DamageSetReportAfterOp(TRUE)` so
wrapped drawing operations notify it after their rendering commands have been
submitted; manually reported paths must call `DamageRegionProcessPending()`
after submission. This is a submission-order guarantee, not GPU completion.
If more damage arrives after a snapshot copy has been queued,
it belongs to a later revision and must schedule another snapshot; it must
never modify the already queued snapshot or a transform consuming it. Every
source-write path must report through Damage or a narrow internal dirty hook.
For `DamageReportNonEmpty`, the callback must clear/re-arm the accumulated
region with `DamageEmpty()` before returning, or later updates may not
schedule work. This boundary proposal still depends on completing the DDX
queue-ordering and dirty-reporting audit.

The IRIS Damage object should be registered as non-internal
(`isInternal = FALSE`) so software cursor drawing bracketed by
`DamageDrawInternal()` is excluded from Window source content. The only
in-tree `DamageDrawInternal()` use is the miSprite software cursor path.
Hardware cursor planes are outside the Window backing Pixmap and are not
source pixels.

The Damage stream is conservative rather than an exact record of source
sample changes. A Window-level listener can receive child-window damage;
Composite also reports border-clip/repaint and some CopyWindow geometry
regions; and the Damage extension permits clients to submit explicit damage
regions. These can cause redundant full-window refreshes even when the
Window's own source samples did not change. The initial profile may tolerate
such false positives, but Damage must be treated as a dirty hint, not proof
that the source pixels changed. Geometry-only changes still do not require a
new content generation by themselves.

The legacy `DamageDamageRegion()` API is documented as compatibility-only,
but existing in-tree paths still call it. It internally performs
`DamageRegionAppend()` followed immediately by
`DamageRegionProcessPending()`, so a listener with report-after enabled is
notified after the call. The glamor Xv path calls it after issuing its GL
draw; EXA's internal migration and glyph-cache paths use `exaPixmapDirty()`
to mark pixmap updates (it is not a generic DDX writer-notification API);
other callers include Composite geometry/repaint bookkeeping, Present flip
completion, XDamage client requests, and xf86 rotation damage. These callers
must be classified by whether they report actual source writes or only
conservative/geometry damage. IRIS itself should use the explicit
Append/ProcessPending pair for new manual writer hooks.

`DamageReportDamage()` is a separate lower-level API: it invokes the
callback of the specific Damage object directly and does not defer that
callback through `pendingDamage` when `DamageSetReportAfterOp(TRUE)` is set.
The XDamage client request calls it on the target's Damage object and can
therefore notify a listener about an arbitrary region without changing pixels.
Xephyr also calls it after a colormap update, but on its own internal
screen-Pixmap Damage object (created with a NULL report callback); that call
does not notify other Damage listeners such as IRIS. Any DDX using this API
with an IRIS-visible Damage object for asynchronous writes must establish its
own post-submission point before calling it.

The in-tree manual Append/ProcessPending paths include software fb
trapezoids/triangles, EXA CompositeRects, glamor CompositeRects, DRI2 PRIME
copy damage, modesetting dirty-pixmap copies, and the modesetting DRI2
front-buffer damage notification. EXA trapezoids/triangles route their final
write through CompositePicture; the fb software trap path reports its direct
pixman write explicitly. The modesetting dirty-pixmap path appends before the
copy and processes after `PixmapSyncDirtyHelper()`; its GL path performs the
required glamor finish before notifying the secondary screen. The software fb
path is synchronous. The Damage layer also wraps ordinary GC operations and
Render Composite/Glyphs. These examples establish useful contracts, not
exhaustive coverage of every DDX or vendor acceleration path.

**Provisional backend support envelope.** Surface publication must be
capability-gated per screen/driver, not assumed for every DDX:
- The MI/fb software path is synchronous. Where its drawing paths are covered
  by the Damage wrappers or the explicit fb damage calls above, a server-side
  snapshot copy can be ordered synchronously.
- Glamor operations use the screen's GL context. A snapshot copy submitted to
  that same context is ordered after earlier glamor writes and before later
  writes. `glamor_egl_flush_fence_fd()` can export an EGL native-fence
  `sync_file` for prior work in that context. If snapshot/transform work runs
  on a different context or queue, the backend must import/wait that fence or
  otherwise prove two-sided ordering; no generic IRIS EGL-fence import/wait
  path has been identified in the current tree. Routine `glamor_finish()`
  / `glFinish()` remains a blocking fallback, not the default.
- EXA requires the source writes and snapshot copy to share the driver's
  ordered engine queue, or a completion wait before a CPU snapshot.
  EXA calls `exaMarkSync()` after ordinary accelerated operations; drivers
  must also call it when their `UploadToScreen()` or `DownloadFromScreen()`
  callbacks are asynchronous. `exaWaitSync()` calls the driver's
  `WaitMarker` before CPU code relies on framebuffer contents. This is
  screen-wide completion, not a per-Pixmap fence; no generic cross-engine
  dependency is provided by EXA.
- Vendor/private DDX, video-engine, or other asynchronous writer paths remain
  unsupported until the driver supplies both accurate dirty reporting and
  the required acquire-plus-exclusion/serialization guarantee.

Routine whole-context `glFinish()`
must not be the default; whether a deliberately synchronous fallback is
offered as a constrained compatibility mode remains TBD. The exact internal
abstraction and backend capability negotiation remain TBD.

The initial profile should conservatively perform a full-window transform for
each published generation. Damage regions are useful for coalescing and
avoiding work when no content changed, but partial destination updates,
copy-forward from older generations, and reuse of a published allocation are
deferred. If additional damage arrives while a transform is in progress, it
belongs to a subsequent source revision and must be retained for a later
generation; it must not alter the transform or destination already in flight.
An unacquired generation may be superseded by a newer completed generation.
An acquired generation remains immutable until its lease is safely released.

The expected generation triggers are:

- successful subscription and first availability of a viewable redirected
  source: publish a full generation;
- non-empty source pixel damage: mark the Surface dirty and coalesce it with
  other damage before starting a transform;
- backing-Pixmap replacement, resize or change of source storage dimensions,
  and resume after loss of viewability: invalidate the pending source
  snapshot and produce a fresh full generation once the new source is ready;
- change to the source Pixel Format, Image Description, alpha/storage
  interpretation, or transform configuration: produce a new generation even
  if no pixel damage was reported, because the meaning or resulting samples
  have changed;
- Window move, stacking, clipping, and visibility changes that do not alter
  the source samples or storage dimensions: do not by themselves require a
  new content generation; Composite remains authoritative for those
  relationships.

Present submission is not itself a generation trigger. A PresentPixmap request
may be queued, delayed by fences or MSC scheduling, copied, skipped, or
otherwise not yet have changed the Window's redirected contents when the
request is accepted. For a manually redirected Window, the Present flip path
rejects the redirected Window backing Pixmap as a flip target; the normal copy
path writes the update into the Window drawable through CopyArea. That actual
copy is the content change and should be observed through Damage, rather than
publishing on request acceptance or relying on Present completion as a
substitute for source damage. The exact integration must still be verified
against the selected Xserver/DDX path.

Damage is the baseline notification mechanism, not a blanket guarantee that
all accelerated or driver-private writes are visible to it. Every supported
path that can modify the redirected source outside the wrapped DIX/Render
operations must report the affected region through the Damage mechanism or
an equivalent narrow internal IRIS dirty hook. If a driver path cannot provide
that guarantee and cannot establish source-write ordering, Surface handoff
must be reported unsupported for that path rather than silently publishing
stale or torn content.

Damage coordinates, clipping, child-window behavior, internal-draw
suppression, and callback ordering must be checked for the actual
Composite/glamor/DDX integration before implementation. In particular,
server-internal operations that intentionally suppress ordinary Damage
notifications need an explicit policy: IRIS must neither miss legitimate
source updates nor recursively treat its own private destination work as
source damage. The listener's internal/non-internal setting and the exact
source-revision boundary remain implementation questions.

The Surface is deliberately separate from Composite's core Pixmap. This
avoids making ordinary core drawing, GC, Render, DRI3, or Pixmap depth/BPP
rules implicitly understand FP16. Extending the existing Composite backing
object would require a separately negotiated format contract throughout
those interfaces and is not part of this design.

The architectural separation is decided, but the following protocol details
remain open and must not be inferred from this section:
- how the compositor proves ownership of Composite redirection and obtains
  authorization to subscribe;
- exact Xinerama/PanoramiX mapping from the logical screen to underlying
  ScreenRec/output objects;
- how generations are announced, acquired, superseded, and released,
  including fences, resize, and consumer disconnect;
- which source-writing DDX/acceleration paths are covered by Damage or
  an equivalent internal dirty hook in the initial profile; Present request
  acceptance/completion is not a substitute for observing the actual write;
- whether a Window may switch between ordinary and IRIS content while
  redirected, and the behavior when the compositor lacks the negotiated
  Surface capability;
- whether the initial implementation needs Surface handoff at all, or only
  the Pixmap and Present metadata portions of IRIS.

This section does not change the existing Present or Composite wire protocols
and does not make Surface handoff a prerequisite for using Image
Descriptions or querying output capabilities.

### 3.2.7. Candidate direct-exposure state and admission hooks

The direct-writer exclusion policy should be represented by a refcounted
server-internal record associated with the actual backing Pixmap/storage
instance, not with a client-visible XID or one resource alias. Multiple
Composite aliases of the same Pixmap must resolve to the same record. The
record remains alive while the Pixmap is retained by a Window, an accepted
snapshot operation, or another server-side reference. A backend that can
replace or alias the physical allocation independently of the PixmapPtr must
also preserve or report the corresponding storage identity; if it cannot,
that allocation path is not eligible for IRIS Surface publication.

The candidate state machine is:

| State | Meaning and permitted transitions |
| --- | --- |
| `AVAILABLE` | No active IRIS source and no known writable direct exposure. A successful direct-writer handoff changes it to `EXPOSED`; successful Surface admission changes it to `PROTECTED`. |
| `EXPOSED` | A writable direct handle or buffer reference has escaped to a client. This is sticky for the lifetime of that backing-storage instance. Surface admission is rejected, even if the alias, GLX drawable, or client XID has since been destroyed. |
| `PROTECTED` | The storage is an active IRIS source. Server-mediated writes are allowed only on a backend with proven dirty reporting and two-sided source-read ordering. Direct writable exports/draw targets are denied. |
| `DRAINING` | The source is no longer current or its subscription is being revoked, but one or more accepted snapshot reads may still access it. Direct writable exposure remains denied until those reads are quiescent; then the record returns to `AVAILABLE`. |

`SUSPENDED` is a Window-subscription condition, not a storage state: the
subscription remains authorized but cannot publish because the Window is
unviewable, the replacement source is not safe, or the backend cannot
currently establish the required source contract. A suspended subscription
does not weaken protection on any storage still retained by an accepted
IRIS read.

Admission and exposure must be serialized in the same server-side critical
section or request-processing order. If a direct export wins first, the
record becomes `EXPOSED` and subsequent subscription fails. If Surface
admission wins first, the record becomes `PROTECTED` and the export is
rejected before the driver creates or returns a client-visible handle. There
must be no interval in which the source is accepted by IRIS but an earlier
export is not yet reflected in its state. Failed or denied export attempts
do not set `EXPOSED`; any partially successful multi-handle transfer does.

On backing-Pixmap replacement, the new storage record must pass the same
admission check and become `PROTECTED` before IRIS samples or publishes it.
If it is already `EXPOSED`, the Window subscription is suspended and no
generation is published from that source. The old source moves to
`DRAINING` and remains protected until every accepted snapshot read has
completed. Unsubscribe, loss of manual Composite redirection, or Context
destruction follows the same drain rule: stop new reads/publications first,
then release source protection only after source-read quiescence. This is
separate from compositor output-buffer leases, which retain transformed
generations after publication.

The initial narrow admission hooks should be placed at the actual producer
boundaries rather than in a blanket XACE `DixWriteAccess` policy:

- **DRI3 single-plane export:** `BufferFromPixmap` looks up the Pixmap with
  `DixWriteAccess`, calls the DDX export hook, then sends an FD. Check
  `PROTECTED` before calling the DDX hook. Mark `EXPOSED` as soon as the FD
  has been successfully handed to the client; do not wait for the X reply,
  because the FD transfer precedes it.
- **DRI3 multi-plane export:** `BuffersFromPixmap` is a second, independent
  export path. It also looks up with `DixWriteAccess` and sends one or more
  FDs before its reply. Apply the same pre-export check and mark `EXPOSED`
  after the first successful FD transfer. If a later FD or reply fails, an
  earlier FD may already have escaped, so the state must remain sticky.
- **DRI2 protocol GetBuffers:** both `GetBuffers` and `GetBuffersWithFormat`
  use the shared reply helper. A Pixmap drawable can receive a real
  `DRI2BufferFrontLeft`; a Window drawable deliberately has that attachment
  filtered out. If the reply for a Pixmap contains FrontLeft, reject it while
  `PROTECTED`, otherwise mark the backing storage `EXPOSED` before attempting
  to send the reply. Marking before the send is deliberately conservative
  because a partially written reply may already have exposed the handle.
  Do not block `DRI2CopyRegion` merely because it has `DixWriteAccess`: it is
  a server-mediated copy and belongs to the Damage/queue-ordering audit.
- **GLX DRI2 MakeCurrent:** the GLX DRI2 loader calls the internal
  `DRI2GetBuffers()` path directly, bypassing the DRI2 protocol reply helper.
  GLX MakeCurrent resolves draw and read drawables separately. Check and
  mark only a direct-rendering Pixmap used in the draw role, before entering
  the driver MakeCurrent path that can hand FrontLeft to the renderer. A
  Pixmap used only in the read role, including read-only texture-from-pixmap
  use, must remain allowed. Mark before the driver call because it may hand
  out the buffer even if MakeCurrent later fails; this possible false
  positive is safer than missing an escaped handle.

The common internal `DRI2GetBuffers()` helper is not by itself the right
place to mark every returned FrontLeft as writable exposure: GLX also uses
that helper for read-role operations, and those must not be conflated with a
draw target. The DRI2 protocol reply and GLX MakeCurrent draw-role boundary
provide the needed distinction. The DRI2 `GetBuffersWithFormat` protocol
request must be covered alongside `GetBuffers`.

Do not install a generic XACE callback that denies every Pixmap
`DixWriteAccess`. Core GC and Render writes, and server-mediated DRI2
copies, also use write access and can remain valid when their Damage and
queue contracts are proven. XACE callback ordering also makes a callback
observation unsuitable as an exact record of a granted access. The
producer-specific hooks above should make the admission decision before
client-visible writable handles are handed out.

The state record is storage-scoped and refcounted, while `EXPOSED` is sticky
only for that storage instance. Destroying a resource alias or GLX drawable
does not clear it. A backend that can re-wrap or import the same physical
allocation through a new Pixmap must either propagate the exposure state
across that alias or refuse to use such imported/shared storage as an IRIS
source; generic DIX cannot infer physical allocation identity from an XID.
Exact private-key placement, helper signatures, locking, error mapping,
backend storage-identity support, and the complete audit of other direct
exporters remain TBD. This is a candidate design, not an approved
implementation contract.

### 3.2.8. Candidate per-screen Surface backend capability gate

Surface support is an end-to-end per-screen capability, not a synonym for
the presence of Glamor, DRI3, EXA, or an FP16 texture format. The server
must not advertise or activate Surface publication unless the selected
screen provider can prove every required part of the source-to-compositor
contract. A partial capability must not be reported as usable Surface
support.

The internal capability assessment should keep these requirements
independent so diagnostics can identify the missing part:

- **Source-write coverage:** every supported writer of the redirected
  Window backing Pixmap reports dirty state at a defined ordering point,
  through the Damage wrappers or a narrow writer hook. Post-submission
  notification is preferred. If a callback precedes actual queue submission,
  the provider must defer snapshot scheduling until submission is guaranteed
  and pair it with the required queue dependency. Child-window and geometry
  false positives are acceptable; silent missed writes are not.
- **Source-revision serialization:** for each writer queue, the provider
  can place the snapshot read after all writes in the selected revision and
  prevent later writes from overlapping that read. A one-way acquire fence
  is insufficient. Synchronous CPU completion, same-queue ordering, or a
  proven two-sided cross-queue dependency may satisfy this requirement.
- **Direct-writer exclusion:** all audited client-visible writable
  buffer/export paths are gated by the storage exposure record, and
  pre-existing exposure is detected before source admission. If a DDX or
  extension path can hand out a writable alias without passing the gate,
  Surface support is unavailable for that screen.
- **Transform target support:** the backend can allocate and render the
  negotiated FP16 compositor format with the required channel and alpha
  semantics, import or sample every supported source format, and validate
  dimensions, modifiers, and resource limits at runtime.
- **Handoff and producer completion:** the backend can export the complete
  buffer descriptor and FDs and provide a producer fence that covers every
  write to the immutable output generation. The compositor must be able to
  wait on that dependency before sampling.
- **Consumer release and reuse:** the backend can import or otherwise
  consume the compositor's release dependency and order reuse after all
  consumer reads. A no-use release is valid only when the consumer submitted
  no read. Without a proven release path, allocations must remain
  quarantined; a timeout is never proof of completion. A backend that
  cannot bound this quarantine safely must not advertise Surface support.
- **Physical lifetime and teardown:** source snapshots, published buffers,
  and their synchronization objects remain valid across Window/Context
  invalidation and provider shutdown. The provider can stop new work,
  unregister callbacks, and retain or quarantine outstanding allocations
  until safe destruction is proven.

These are conjunctive requirements for the initial asynchronous Surface
profile. A provider may expose narrower internal diagnostics or a future
separately specified synchronous profile, but it must not turn a missing
requirement into a best-effort or silently blocking fallback. In particular,
routine whole-context `glFinish()` is not the default substitute for missing
cross-queue synchronization.

The current audited backends illustrate the distinction:

- **MI/fb software:** relevant software writes and snapshot copies are
  synchronous where covered by Damage. This can satisfy source reporting
  and source ordering for those paths, but does not by itself provide the
  FP16 allocation, compositor FD handoff, or GPU release-fence lifecycle.
- **Glamor:** operations and snapshot copies on the same screen GL context
  are ordered. `glamor_egl_flush_fence_fd()` can export a native-fence
  `sync_file` for preceding work in that context. The current tree has no
  corresponding generic IRIS import/server-side wait path for a compositor
  release fence, and the export helper does not order client DRI3, other GL
  contexts, video engines, or private queues. Glamor alone therefore does
  not prove the complete asynchronous Surface contract.
- **EXA:** a driver may prove same-engine queue ordering, while
  `exaWaitSync()`/`WaitMarker` provides screen-wide completion for CPU
  access. It is not a generic per-Pixmap fence or a release-fence import
  mechanism. The actual driver must additionally cover asynchronous
  UploadToScreen/DownloadFromScreen callbacks and all other writers.
- **DRI2 PRIME shared backing:** `DRI2UpdatePrime()` can call
  `PixmapShareToSecondary()` on the drawable's current backing Pixmap,
  including a redirected Window backing Pixmap. The modesetting
  `ms_dri2_copy_region2()` path can then perform the server-mediated
  FrontLeft copy through that secondary-screen alias. DRI2 reports Damage
  on the original drawable after the copy, but this does not prove that a
  snapshot on the primary screen's queue is ordered after the secondary
  GPU write. This is not a client-visible writable export and must not set
  `EXPOSED`; it is a distinct writer queue and shared-storage alias. The
  storage record must cover both Pixmap objects, and the affected Window
  Surface is unsupported until the backend proves two-sided ordering across
  the primary/secondary queues.
- **Vendor/private DDX and video engines:** unsupported until both dirty
  reporting and two-sided synchronization are explicitly provided and
  audited. The absence of a generic hook must not be treated as evidence
  that writes are synchronous.

Capability is evaluated for the complete screen/provider instance and its
active runtime configuration. It must not be inferred from a single
successful FP16 allocation, a DRI3 version, a Present version, or a
standalone native-fence export. IRIS Surface remains independent of the
DRI3 and Present protocol extensions; those APIs may be used internally as
implementation building blocks but are not prerequisites for the public
Surface contract.

If any required capability is absent or later becomes unavailable, the
server must not publish a new Surface generation from that provider. It
must suspend or revoke the affected subscription according to the
established lifecycle rules, preserve already acquired output leases, and
keep legacy Composite behavior unchanged. The exact capability-query
representation, runtime transition events, and whether a constrained
synchronous profile is worth specifying remain TBD.

### 3.2.9. Candidate DIX storage-record attachment and destruction

The Pixmap exposure record should use existing DIX private storage rather
than extending `PixmapRec` or `ScreenRec`. `PixmapRec` already contains
`devPrivates`, and `PRIVATE_PIXMAP` is an existing screen-specific private
type. A pointer-sized private key can attach the IRIS record to each
Pixmap; the key's value is a reference to the storage-scoped state described
in §3.2.7. Per-screen provider state can similarly use the existing
`PRIVATE_SCREEN` mechanism. This avoids changing public or driver-visible
structure layouts.

The key must be registered during server extension initialization, before
`PixmapScreenInit()` computes `totalPixmapSize` and before root-window and
other normal Pixmap allocation begins. `PRIVATE_PIXMAP` has no late-object
fixup path: registration after Pixmap objects have been created is not a
safe lazy-initialization strategy. The implementation must verify that no
DDX has allocated Pixmaps before the IRIS key is registered; if that
startup ordering cannot be guaranteed, the design needs a different
attachment mechanism rather than a late private-key registration.

`dixFiniPrivates()` only finalizes the private allocation accounting; it
does not invoke a per-key destructor. The private pointer therefore needs
an explicit cleanup path. The current DIX internal
`dixScreenHookPixmapDestroy()` hook is a candidate: DIX invokes it only
when the Pixmap is actually being destroyed (reference count reaches one),
and before calling the DDX `ScreenRec->DestroyPixmap()` procedure. The
IRIS callback can detach the private pointer and drop the Pixmap-owned
reference to the record without wrapping or replacing the DDX destroy
procedure. This callback is distinct from ordinary Pixmap unref operations;
it must not run while a Composite alias, Window, or accepted source read
still retains the Pixmap.

Accepted source reads that still need the Pixmap must retain a Pixmap
reference, so the final destroy hook cannot run until those reads have
released it. If an asynchronous backend retains only a physical storage
reference rather than a PixmapPtr, the IRIS storage record must separately
retain that backend object and its own lifetime until the backend reports
safe completion. The hook drops only the Pixmap's ownership reference; it
must not free a record still retained by an accepted operation or backend.

The DRI2 PRIME path is a concrete instance, not merely a theoretical alias:
`DRI2UpdatePrime()` obtains the drawable's current Pixmap, calls
`PixmapShareToSecondary()`, and caches the secondary Pixmap while its
`primary_pixmap` still matches. In modesetting, `ms_dri2_copy_region2()`
uses that secondary drawable for the FrontLeft copy when the DRI2 screen
differs from the Window's screen. The generic DRI2 copy path calls
DamageRegionAppend/ProcessPending on the original drawable after the driver
copy callback returns. In modesetting,
ms_dri2_copy_region2() explicitly queues batch work for later submission from
the flush-callback chain before the DRI2 reply or swap event. Therefore the
Damage notification can precede actual queue submission; it is only a dirty
indication and must not start a cross-queue snapshot immediately. The
provider must defer the snapshot until the writer submission boundary is
reached and establish a two-sided dependency across the secondary/primary
queues, or mark that Window's Surface path unsupported.

The current modesetting/GLAMOR call chain makes the distinction concrete.
`ms_dri2_copy_region2()` queues the GC CopyArea operation and explicitly
defers batch submission. The generic DRI2 path reports Damage immediately
after the DDX callback returns. Damage is therefore not the submission
boundary and must not trigger the snapshot.

The server has a more suitable ordering hook than its BlockHandler:
`ProcDRI2CopyRegion()` queues the DRI2 reply after `DRI2CopyRegion()`
returns. `FlushClient()` invokes the global `FlushCallback` immediately
before writing buffered output to the client. A DDX can register a callback
there and, when it has pending DRI2 PRIME writes, flush the relevant GL
context and export a fence before the DRI2 round-trip reply reaches the
client. This is the right candidate boundary for preserving the DRI2
round-trip ordering. It can also cover swap-completion output, provided the
pending writer is recorded before that output is flushed.

Do not substitute the modesetting BlockHandler for this hook. The server
calls `BlockHandler()` from `WaitForSomething()`, whereas the dispatch
loop calls `FlushAllOutput()` after processing a client slice. The
BlockHandler is therefore not, by itself, proof that GL work has been
submitted before the DRI2 reply is written. The comment in
`ms_dri2_copy_region2()` refers to a "flush callback chain", but no
GLAMOR/modesetting registration on the OS `FlushCallback` was found in the
current tree. The precise existing chain alluded to by that comment remains
unidentified; an implementation must not silently assume it is the
BlockHandler chain.

`glamor_egl_flush_fence_fd(screen)` is a suitable producer-side building
block once called at the verified pre-reply boundary: it makes that screen's
GL context current, creates an EGL native-fence sync, calls `glFlush()`,
and duplicates the native fence FD. The resulting `sync_file` represents
preceding commands in that GL context. For batching, the DDX can retain a
pending-write list and export one fence for the flushed batch, associating
that fence with every affected storage record, rather than forcing a flush
for each CopyArea.

The consumer-side candidate is to import that `sync_file` into the
primary screen's EGL context as an `EGL_ANDROID_native_fence_sync` object
and enqueue `eglWaitSyncKHR()` (requiring `EGL_KHR_wait_sync`) before
issuing the primary snapshot commands. This is a GPU-side wait in the
consumer command stream, not a CPU wait. The current Xserver tree has the
producer/export half but no corresponding generic EGL native-fence
import/wait helper; capability probing and runtime import failure handling
would be required. The FD ownership transfer on successful EGL import must
be handled according to the EGL extension contract.

DRI3 1.4 syncobj support is related infrastructure, not a complete shortcut.
GLAMOR already imports a `sync_file` into a screen-local timeline syncobj
and can export timeline points as `sync_file` FDs. Its import path falls
back to a CPU poll if DRM import fails. The DRI3 request path associates an
imported syncobj with a drawable's screen, but does not itself enqueue a
GPU wait in the IRIS snapshot context. The kernel supports sharing syncobjs
between DRM drivers and importing/exporting their fences as `sync_file`;
that makes a cross-driver bridge plausible, but the EGL import/wait still
needs to be supported by both relevant drivers. DRI3's current
`SetDRMDeviceInUse` handling also explicitly leaves device-specific
multi-GPU modifier negotiation unfinished.

The writer-to-snapshot dependency is only one half of the lifetime problem.
After the DRI2 reply is sent, the client may submit more work. If that work
can write the same shared storage while the primary snapshot is still
reading it, a wait queued only on the primary context is insufficient: it
does not order the client's or secondary screen's writer context after the
snapshot. Correctness therefore also requires one of the following:
- keep the DRI2 reply blocked until the primary snapshot has finished reading
  the shared storage;
- provide a reverse dependency that the subsequent writer actually waits on;
- prove that the next writer uses different storage until the snapshot is
  complete, and serialize any later copy back into the shared front storage.

The current modesetting DRI2 buffer lifecycle provides a promising
implementation shape for this reverse dependency. In
`ms_dri2_create_buffer2()`, a FrontLeft buffer whose drawable Pixmap belongs
to another Screen is not reused as that primary Pixmap; a secondary-local
Pixmap is allocated instead. For the actual server-side FrontLeft copy,
`ms_dri2_copy_region2()` calls `DRI2UpdatePrime()`, which creates or reuses
a secondary Pixmap alias of the primary Pixmap with
`PixmapShareToSecondary()`, and routes the copy destination to that alias.
The normal PRIME `DRI2SwapBuffers()` path is the blit path from BackLeft to
FrontLeft (`pPriv->prime_id` disables the scheduled-swap path). Thus the
client's next-frame BackLeft rendering is normally on a different Pixmap;
the shared primary front backing is written by the server-mediated copy.

This suggests a non-blocking two-way protocol for the DRI2 PRIME path:
1. Before a server-side copy writes a shared FrontLeft backing, import and
   enqueue a GPU wait in the secondary GL context for the last snapshot-read
   completion fence associated with that storage.
2. Queue the CopyArea operation and record the affected storage identity.
3. At the pre-reply `FlushCallback`, flush the secondary context and export
   one writer fence for the pending batch. Associate it with every affected
   storage record and queue the primary snapshot after waiting on that fence.
4. After the primary snapshot has finished reading the shared backing into
   private snapshot storage, export a completion fence and retain it as the
   release dependency for the next server-side copy to that backing.

This allows the client to render its next frame into the separate BackLeft
Pixmap while the primary snapshot reads FrontLeft; the next copy back into
FrontLeft waits on the previous snapshot's completion. It avoids holding the
DRI2 reply for the duration of the snapshot, provided that the buffer
lifecycle and every write path really obey this separation. The DDX must
insert the reverse wait before queuing the next CopyArea, not in the
pre-reply callback after that write has already been queued.

This candidate covers only writes routed through the DRI2 PRIME
`CopyRegion2` path. Any direct writer to the shared primary backing, any
other DDX write path, or any path that bypasses the secondary GL context
must be excluded unless it consumes the same release dependency. The
implementation audit must verify all FrontLeft/FakeFrontLeft attachment
cases, buffer reuse/reallocation, alias replacement, and all writers to the
shared storage before treating this as sufficient. If that cannot be proven,
the implementation must keep the DRI2 PRIME Surface path unsupported.


If the primary EGL driver cannot import/wait on the secondary fence, a
CPU-side wait on the `sync_file` (or a synchronous `glamor_finish()`
fallback on the producer) can preserve correctness but may stall the
server. If neither a GPU-side dependency nor a reliable synchronous
fallback is available, the affected Window's Surface path remains
unsupported. No path may infer completion from Damage or from an
unverified BlockHandler ordering.

The storage-identity requirement in §3.2.7 also applies to shared Pixmap
backings. In particular, Xserver has `PixmapShareToSecondary()` and
`SetSharedPixmapBacking()` paths in which distinct Pixmap objects can refer
to shared physical storage; `PixmapRec::primary_pixmap` records one such
relationship. A private record keyed only by PixmapPtr is insufficient
unless the DDX/provider propagates a common storage identity or shares the
exposure record across those aliases. If the backend cannot do so, shared
or secondary-GPU aliases must be excluded from Surface source eligibility.

The private-key registration point, per-screen destroy-hook registration
and unregistration order, shared-backing propagation, and interaction with
DDX-specific Pixmap destruction remain implementation-audit items. This is
a candidate internal attachment strategy, not an ABI or implementation
decision.

#### 3.2.9.1. DRI2 PRIME writer-path audit (initial master 366434b94001037a44f598a2fe084e2be297d524; revalidated HDR branch 6c73a1d1bea22690c9c39db16de43a8fbc04df1a)

The in-tree writer-path audit narrows the candidate's scope:

- The only in-tree caller of `DRI2UpdatePrime()` is modesetting's
  `ms_dri2_copy_region2()`, reached through the generic DRI2
  `dri2_copy_region()` callback dispatch. The only in-tree caller of
  `PixmapShareToSecondary()` for this relationship is
  `DRI2UpdatePrime()`; the other caller is RandR's independent
  `rrCreateSharedPixmap()` scanout-sharing path.
- In modesetting `ms_dri2_copy_region2()`, only a destination attachment
  of `DRI2BufferFrontLeft` is redirected through `DRI2UpdatePrime()`
  when the drawable belongs to another Screen. A destination
  `DRI2BufferFakeFrontLeft` remains the secondary-local DRI2 buffer.
  Copies from FakeFrontLeft *to* FrontLeft still enter the shared-alias
  path because the destination is FrontLeft.
- The DRI2 protocol CopyRegion request and the PRIME
  `DRI2SwapBuffers()` BackLeft-to-FrontLeft blit converge on
  `DRI2CopyRegion()`. The PRIME swap path is a blit because
  `pPriv->prime_id` disables the scheduled-swap path. The GLX DRI2 loader
  also calls `DRI2CopyRegion()` directly through `copy_box()`: its
  CopySubBuffer callback writes BackLeft to FrontLeft, its WaitGL callback
  writes FakeFrontLeft to FrontLeft, and its DRI2 loader
  `dri2FlushFrontBuffer()` callback also writes FakeFrontLeft to FrontLeft.
  By contrast, initial FakeFrontLeft population, swap-completion
  FakeFrontLeft refresh, and GLX WaitX copy FrontLeft to FakeFrontLeft and
  are reads from the shared backing, not writers to it. All audited
  FrontLeft writes still converge on the DDX `CopyRegion2` callback, but
  not all are initiated by the DRI2 protocol request path.
- The separate RandR shared-scanout path is not the same backing object:
  it creates its own primary/secondary Pixmap pair and updates it through
  `PixmapStartDirtyTracking()` / `PixmapSyncDirtyHelper()`. It must not be
  conflated with the DRI2 redirect Pixmap or treated as a writer to that
  DRI2 storage record.

This is a bounded in-tree result, not a proof for vendor/private DDX code or
out-of-tree writers. Before enabling the Surface path, the implementation
must still reject or explicitly support any writer that can access the same
physical backing outside this modesetting DRI2 callback.

#### 3.2.9.2. Storage replacement and teardown constraints

The synchronization object must follow the lifetime of the *physical backing*,
not the Window XID, DRI2 drawable, or Pixmap pointer alone. The following
source-level details constrain that design (Xserver master
`366434b94001037a44f598a2fe084e2be297d524`).

**Current DRI2 alias ownership**

- `PixmapShareToSecondary(primary, secondary)` creates a secondary Pixmap,
  increments `primary->refcnt`, and stores `secondary_pixmap->primary_pixmap`.
  That increment is an additional primary reference owned by the sharing
  relationship; it is not the DRI2 redirect-Pixmap's original reference.
- When a cached alias becomes stale, `DRI2UpdatePrime()` calls
  `PixmapUnshareSecondaryPixmap()`, calls `dixDestroyPixmap()` once on the
  old primary, destroys the secondary Pixmap, and clears the alias pointer.
  The one primary unref balances the sharing relationship when the primary
  is otherwise owned by the screen/window.
- A DRI2 redirect Pixmap created by `DRI2UpdatePrime()` has its own original
  reference, held through `pPriv->redirectpixmap`. Sharing it adds a second
  reference. These two ownership roles must not be conflated.

**Redirect replacement finding**

When redirect dimensions or depth no longer match, `DRI2UpdatePrime()`
creates a new Pixmap and calls `ReplaceScanoutPixmap(drawable, new, TRUE)`.
On success it overwrites `pPriv->redirectpixmap` with the new pointer.
`RRReplaceScanoutPixmap()` updates the affected CRTC scanout-Pixmap pointers
and applies the CRTC update; it does not destroy or unref the old Pixmap.

The old redirect pointer is not saved across this assignment. If an old
secondary alias exists, the subsequent stale-alias path releases the
sharing-reference on the old primary and destroys the secondary Pixmap, but
does not release the old redirect Pixmap's original DRI2-owned reference.
If alias creation had previously failed and no secondary alias exists, the
old redirect Pixmap's original reference is likewise lost. This is a
Pixmap-reference leak in the inspected replacement path, not merely an
unproven fence-lifetime concern.

The replacement must become transactional:

1. Keep the old redirect pointer and its storage record locally.
2. Allocate and fully initialize the candidate new Pixmap.
3. Attempt `ReplaceScanoutPixmap(drawable, new, TRUE)`; on failure, destroy
   only the candidate and leave the old redirect/alias/storage association
   intact.
4. Once replacement succeeds, publish the new redirect pointer and retire
   the old alias and redirect ownership explicitly. The alias's shared
   reference and the redirect's original reference are separate unrefs.
5. Do not release the old physical backing until both its GPU dependencies
   and any scanout/KMS use have completed. A successful CRTC pointer update
   is not, by itself, proof that every previously queued GPU operation or
   display-engine use has retired.

The path where the Window stops using the screen Pixmap also disables the
redirect scanout and destroys the redirect Pixmap while the cached secondary
alias can still exist until the later stale-alias check. This ordering must
be routed through the same retire mechanism rather than freeing the backing
as a side effect of dropping the DRI2 owner reference.

**Drawable teardown and shared-backing detach**

A fresh audit of Xserver master
`65f586fd00ef2056f84e8747ec20bd41ba129d48` confirms that the missing
`PixmapUnshareSecondaryPixmap()` call in DRI2 drawable teardown leaks the
ordinary-PRIME modesetting backing BO:

- The DRI2 drawable-resource cleanup destroys the cached primary sharing
  reference and secondary Pixmap, but does not call
  `PixmapUnshareSecondaryPixmap()` first.
- In ordinary PRIME, `msSetSharedPixmapBacking(..., -1)` delegates to
  `drmmode_SetSlaveBO(..., -1, ...)`, which destroys and clears the
  secondary Pixmap's `msPixmapPriv.backing_bo`.
- The modesetting Pixmap private record is screen-specific storage with no
  Pixmap destruction callback that releases `backing_bo`. GLAMOR's
  `glamor_destroy_pixmap()` destroys its FBO when the Pixmap refcount reaches
  one and calls `fbDestroyPixmap()`; it does not release the separate
  modesetting `backing_bo`.
- The stale-alias DRI2 path and RandR's `rrDestroySharedPixmap()` both call
  `PixmapUnshareSecondaryPixmap()` before destroying the secondary Pixmap.
  The DRI2 drawable-resource cleanup does not. Therefore ordinary-PRIME
  drawable destruction leaves the imported GBM BO reference unreleased.

The teardown path should unshare the secondary Pixmap before destroying it.
The reverse-PRIME branch also needs a small semantic correction: currently
`msSetSharedPixmapBacking(..., -1)` falls through to
`glamor_back_pixmap_from_fd(..., -1, ...)`, which attempts an import with an
invalid FD and returns failure. The DIX unshare helper ignores that result,
and the only current call sites destroy the secondary Pixmap immediately
afterward; GLAMOR's Pixmap destruction then releases its imported FBO/EGLImage
resources. This is not the ordinary-PRIME BO leak, but the reverse-PRIME
unshare operation should be made an explicit successful no-op for the
immediately-destroyed alias, or the API should define a real detach operation.
Do not attempt to import FD -1.

Add regression coverage for DRI2 drawable teardown in ordinary PRIME (the
backing BO must be destroyed exactly once), stale-alias replacement, RandR
shared-Pixmap teardown, and reverse PRIME (no invalid-FD import attempt and
the GLAMOR backing released by Pixmap destruction). Preserve the distinct
primary sharing reference and redirect-owner reference accounting.

**Confirmed generic alias-construction failure paths**

The current `dix/pixmap.c:PixmapShareToSecondary()` implementation has
three unchecked or unbalanced failure paths:

- It does not check the result of `secondary->CreatePixmap()` before
  passing the returned pointer to `ModifyPixmapHeader()`.
- It ignores the boolean result of `secondary->ModifyPixmapHeader()` and
  proceeds with a potentially incompletely initialized Pixmap.
- It increments `primary->refcnt` and stores `spix->primary_pixmap`
  before `SetSharedPixmapBacking()` succeeds. If the latter fails, it
  calls `dixDestroyPixmap(spix, 0)` but does not release the primary
  reference.

The last item is now confirmed against the destroy implementation, not just
inferred from the helper: `dixDestroyPixmap()` dispatches to the secondary
Screen's `DestroyPixmap`; the GLAMOR implementation calls
`glamor_pixmap_destroy_fbo()` when appropriate and then
`fbDestroyPixmap()`. Neither path releases the referenced primary Pixmap.
The failed shared-backing setup therefore leaks the primary reference.

Alias construction must be transactional. Check Pixmap allocation and header
initialization, and define an explicit unwind for every failure after the
backing handle is created. The unwind must detach any partially installed
secondary backing as required by the active DDX, release the secondary
Pixmap, release the primary sharing reference exactly once if acquired, and
close or transfer the exported/imported handle exactly once. Do not assume
that the generic secondary Pixmap destroy operation releases the primary
reference.

The modesetting handle audit now establishes a concrete ordinary-PRIME
failure leak and a different reverse-PRIME ownership rule:

- `msSharePixmapBacking()` obtains an exported FD through
  `glamor.shareable_fd_from_pixmap()`.
- In ordinary PRIME, `msSetSharedPixmapBacking()` delegates to
  `drmmode_SetSlaveBO()`. That function calls `gbm_back_bo_from_fd()`;
  it closes `fd_handle` only after a successful import. If GBM import fails
  (including the early `calloc()` failure in `gbm_back_bo_from_fd()`),
  it returns FALSE without closing the FD. The caller therefore still has to
  close it on that failure path.
- In reverse PRIME, `msSetSharedPixmapBacking()` calls
  `glamor.back_pixmap_from_fd()` and closes every non-`-1` FD immediately
  after the call, regardless of the returned success value.

The generic helper/DDX contract must therefore make FD ownership explicit:
ordinary PRIME consumes the FD only on successful import, while the reverse
path consumes it on both success and failure. A generic cleanup that closes
on every failed `SetSharedPixmapBacking()` would double-close the reverse
path; one that assumes every DDX consumes on failure leaks the ordinary-PRIME
FD.

A further DIX ordering issue makes the exported handle leak possible before
`SetSharedPixmapBacking()` is called at all. `PixmapShareToSecondary()`
currently calls `primary->SharePixmapBacking()` first, which returns the
exported handle, and only afterwards calls `secondary->CreatePixmap()`.
If Pixmap allocation fails, the current code does not check the NULL result
before passing it to `ModifyPixmapHeader()`; it can dereference the NULL
Pixmap, and there is no handle-release callback to clean up the already
exported handle on a corrected early-return path. The robust ordering is to
allocate and initialize the secondary Pixmap first, then export the handle.
The DDX contract must additionally define that
`SetSharedPixmapBacking()` consumes the handle on both success and failure;
the modesetting ordinary-PRIME path must be fixed to close it on import
failure, matching the reverse-PRIME path's consume-on-return behavior.

**Additional GBM import failure allocation leak**

In `drmmode_bo.c:gbm_back_bo_from_fd()`, `bo_priv_t *data` is allocated
before calling `gbm_back_bo_from_fd_internal()`. If both import attempts
fail, the function returns NULL without freeing `data`. The same leak
occurs if an import returns a BO but `gbm_bo_map_or_free()` rejects it:
that helper destroys the BO before user data has been attached, and the
allocated `data` is not released. Only the successful path attaches
`data` through `gbm_bo_set_user_data()`, where the BO destroy callback
later frees it. All unsuccessful paths must explicitly free `data`, while
preserving any valid mapping/unmapping state. Tests should inject allocation,
import, and map failures independently.

Fix the contract or normalize ownership in the modesetting wrapper, then
test each failure point (including the GBM allocation/import/map failures) in
both PRIME modes.

**Storage identity and generation**

A Pixmap pointer alone is not a universal storage identity. GLAMOR contains
`glamor_egl_exchange_buffers()`, which exchanges FBO and EGLImage/type
associations between two Pixmap objects without changing their Pixmap
addresses. If that operation can affect a DRI2-shared Pixmap, a record keyed
only by Pixmap pointer would silently continue to refer to the old storage.

The implementation must use a stable backing identity plus a generation, or
prove that every in-place backing replacement is excluded for the lifetime
of a published DRI2 PRIME alias. Any import, BO/FBO/EGLImage exchange,
reallocation, or backing replacement that changes the storage association
must either:
- create a new storage record and retire the previous generation; or
- be prohibited while that Pixmap generation is shared or has in-flight
  writer/snapshot/display-engine references.

The generation belongs to the backing association, not the Window. Pixmap
object references alone are insufficient if the driver can replace the BO
behind a still-live Pixmap pointer.

**Required storage-record lifecycle**

Use a refcounted storage record with at least these logical ownerships:
- current DRI2 redirect/alias association;
- secondary imported-alias lifetime;
- queued secondary-writer work;
- queued primary-snapshot read work;
- outstanding scanout/KMS use, where applicable.

The record tracks its backing identity/generation, the primary and secondary
Pixmap associations (with explicit Pixmap references where required), the
last secondary-writer fence, the last primary-snapshot-completion fence, and
whether it is current or retired. A Window/XID destruction or redirect
replacement removes the current association; it does not destroy a retired
record while any queue or scanout reference remains.

For each generation, ordering is:
1. Before a new secondary FrontLeft write, enqueue a wait on the last primary
   snapshot-completion fence.
2. Queue the write, flush the secondary context, and publish its writer fence.
3. The primary snapshot waits on that writer fence before reading.
4. After the snapshot has finished reading, publish its completion fence.
5. Retain both dependencies and the backing until all consumers have retired;
   then close fence FDs and release Pixmap/BO references.

Fence FDs are resources with explicit ownership. Importing an FD into EGL
transfers ownership only on successful import according to the extension
contract; duplicate an FD when the storage record must retain one while a
separate import consumes another. Every failed import/export and every
partial initialization path must leave exactly one clearly owned FD or close
it.

If any required wait/fence operation or storage-record allocation fails, do
not silently continue with an unsynchronized shared-backing access. Use a
proven synchronous fallback (including waiting for the opposite queue and
finishing the local context) or fail closed by disabling/rejecting this
Surface path before it becomes active. Since the DDX CopyRegion callback is
void, the implementation must define and test this failure behavior rather
than assuming it can propagate an error to the DRI2 caller.

Required lifecycle tests include: successful and failed alias creation;
redirect replacement with and without a cached alias; resize/depth change;
transition away from the screen Pixmap; drawable destruction with both queue
fences outstanding; storage-generation change behind a stable Pixmap pointer;
scanout replacement while the old backing is still in use; both ordinary
PRIME and reverse-PRIME detach/destruction; and allocation/import/export
failure at each transition.

#### 3.2.9.3. FlushCallback registration lifecycle

The OS `FlushCallback` is a global callback list. `FlushClient()` invokes
it only when a client has buffered output, immediately before writing that
output. The Record extension already registers and unregisters a callback
on this list with `AddCallback()` / `DeleteCallback()`. This is not a
complete DRI2 PRIME writer boundary: GLX DRI2 invokes `DRI2CopyRegion()`
through `copy_box()` from `__glXDRIdrawableCopySubBuffer()`,
`__glXDRIdrawableWaitGL()`, and `dri2FlushFrontBuffer()`. The GLX
WaitGL and CopySubBufferMESA request handlers return `Success` without
queuing a reply, and the loader flush callback is not tied to client output.
Consequently, no `FlushClient()` call is guaranteed before the client or
driver continues. A modesetting implementation must not rely on the global
callback as the sole writer submission boundary.

The robust candidate is to establish the writer fence in the DDX
`ms_dri2_copy_region2()` path itself, after queuing a FrontLeft-destination
CopyArea and before returning to its caller: flush the secondary GLAMOR
context and export a fence for that write. The reverse primary-snapshot
completion wait must still be enqueued before the CopyArea. This handles
protocol and GLX-internal callsites uniformly, at the cost of potentially
exporting more fences. Batching is valid only if a separate explicit
boundary is proven to cover every caller; the OS `FlushCallback` alone
does not. A callback registered there may remain an optimization for
protocol-output paths, not a correctness prerequisite.

If an implementation nevertheless registers a global callback, it must:

- keep callback data valid for the entire registration lifetime;
- unregister it in the Screen close path before freeing per-screen state;
- tolerate invocation for an unrelated client's output and do nothing when
  that Screen has no pending DRI2 PRIME writes;
- avoid assuming callback ordering relative to other registered callbacks;
- ensure the callback only submits/exports pending work and cannot recursively
  trigger unsafe output flushing.

The modesetting lifecycle provides a concrete registration/unregistration
location. ScreenInit installs the modesetting CloseScreen wrapper before it
calls `ms_dri2_screen_init()`. CloseScreen calls `ms_dri2_close_screen()`
before tearing down the remaining DRM/GLAMOR state, and that function
currently delegates to `DRI2CloseScreen()`. A future callback can therefore
be registered as part of successful `ms_dri2_screen_init()` and removed at
the beginning of `ms_dri2_close_screen()`, before DRI2 and per-screen state
are released. If callback registration fails after `DRI2ScreenInit()` has
succeeded, the failure path must explicitly unwind DRI2 initialization rather
than leave a partially initialized screen.

No modesetting/GLAMOR registration on OS `FlushCallback` exists in the
inspected tree. The pre-reply hook remains a viable integration candidate,
not an implementation-ready guarantee: callback reentrancy and interactions
with other callbacks (notably Record's output-flush callback) still require
careful handling.


### 3.2.9.4. Source revision boundary and writes concurrent with a transform

A Surface generation MUST describe one complete, immutable source snapshot.
The implementation must distinguish four different points in the pipeline:

1. a dirty notification says that a refresh may be needed;
2. writer submission establishes where a source update sits in its producer
   queue;
3. snapshot-read completion establishes when the live source may be written
   again by another queue;
4. transform completion makes the immutable result eligible for publication.

These points are not interchangeable. In particular, Damage is not a source
revision boundary, a producer fence is not a write-exclusion mechanism, and
transform completion is not the point at which the live source becomes safe
to reuse.

**Internal revision identity.** Each Surface maintains a server-internal
monotonic dirty serial. Supported writer paths advance or mark this serial
only at a defined post-submission point. Damage callbacks may coalesce several
writes and may report conservative false positives; the serial is therefore
an ordering token, not a pixel-change count or content hash. A snapshot records
the dirty serial observed when its source-read operation is placed in the
ordered source queue, together with the backing-storage identity/generation,
dimensions, Pixel Format, Image Description, and relevant transform
configuration. This captured tuple is immutable for the lifetime of the
snapshot. The internal source serial is distinct from the context-wide public
Surface generation number, which is assigned when transformed content is
ready to announce.

**Snapshot procedure.** The initial profile uses a fresh, private snapshot
allocation rather than transforming directly from the live Window backing
Pixmap:

1. Coalesce pending dirty indications. Before starting a snapshot, retain the
   current storage record and the immutable source/transform metadata needed
   for the operation, and allocate a fresh private snapshot destination.
2. Establish dependencies for every write submitted before the selected
   source revision. The snapshot read/copy is queued after those writes.
3. Establish write exclusion for the duration of that source read. Every
   later write to the same physical backing must be ordered after the snapshot
   read completes. Queue order provides this automatically when both
   operations use the same ordered queue. A different writer queue must wait
   on a snapshot-read completion dependency before modifying the backing.
4. Copy the complete source image into the private snapshot. The copy's
   position in the ordered producer stream is the source-revision boundary.
   The snapshot must not be published or transformed until its copy is
   complete and its producer dependency is available.
5. Once the source read has completed, release the source-read protection and
   the source Pixmap/storage reference held for that read. The live Window
   backing may then accept later writes. The color transform consumes only the
   private snapshot and must never sample the live mutable backing Pixmap.
6. Publish the resulting Surface generation only after the transform has
   completed and its output producer dependency is available. The private
   snapshot remains immutable until the transform releases it.

The source is protected only for the snapshot-read interval, not for the
entire color-transform interval. This is the key concurrency boundary:
client or server-mediated writes may continue to update the live source while
a transform is running, because that transform reads a different,
server-owned immutable snapshot. Holding the source Pixmap reference protects
its lifetime but does not, by itself, prevent concurrent modification.

**Writes arriving during snapshot or transform work.** A write submitted
after the snapshot-copy command has been ordered belongs to a later dirty
serial and MUST NOT modify the snapshot already in flight. Its notification
is accumulated for a subsequent snapshot. Multiple later writes may be
coalesced; the next snapshot captures the latest complete source state after
all corresponding writer dependencies have been established. A Damage callback
must not restart, mutate, or append into an already queued snapshot or a
transform consuming that snapshot.

The initial profile SHOULD serialize transforms per Surface: at most one
transform job is active for a Surface, while source writes continue normally.
Dirty indications received during that job are coalesced and cause a new
snapshot after the current transform has completed. This bounds private
snapshot memory and ensures public generations are announced in source
revision order without requiring out-of-order completion reconciliation.
Serialization applies to transform jobs, not to client writes or to the
source-read interval. A later profile may allow concurrent transforms only
if it preserves source-revision ordering, discards stale unacquired results
safely, and never announces an older source revision after a newer one.

An acquired generation remains immutable until its lease is safely released,
regardless of later source revisions, Window changes, or Context destruction.
An unacquired completed generation may be superseded according to the
generation-retirement rules. Replacing the Window backing Pixmap or its
physical storage creates a new storage generation; the old storage record
remains in DRAINING until every accepted snapshot read against it has
completed. A transform that already owns a private snapshot does not need to
retain the old live source storage.

**Two-sided synchronization.** For a source writer queue W and snapshot queue
S, correctness requires both directions:

- prior-write dependency: S must wait for all W writes included in the
  selected source revision before reading the backing;
- later-write exclusion: every subsequent W write to that same backing must
  wait until S has completed its read.

An acquire fence provides only the first direction. A Pixmap reference,
Damage notification, XACE access check, or storage-record refcount provides
neither GPU ordering nor later-write exclusion. A same-queue command sequence
or a synchronous software copy may provide both. A cross-queue implementation
must provide explicit dependencies in both directions, or use a proven
synchronous fallback. If neither can be established, the affected Surface
source path is unsupported and must not be advertised as available.

**Modesetting DRI2 PRIME application.** The current Xserver
`feature/hdr-color-management` audit at
`6c73a1d1bea22690c9c39db16de43a8fbc04df1a` confirms that the
modesetting `ms_dri2_copy_region2()` path can queue a FrontLeft CopyArea
against a secondary-screen shared-Pixmap alias. The generic DRI2 copy path
reports Damage after the DDX callback returns, but the callback currently
queues the GLAMOR operation without exporting a writer fence. The source
Damage report therefore cannot be treated as proof that the secondary queue
has submitted or completed the write.

For this path, the required candidate ordering is:

1. Before queuing a new secondary FrontLeft write, enqueue a wait for the last
   primary snapshot-read completion dependency associated with that backing.
2. Queue the CopyArea write to the secondary shared alias.
3. Before returning from `ms_dri2_copy_region2()`, submit/flush the relevant
   secondary GLAMOR context and export a writer fence for that write. The
   subsequent Damage notification can then mark a new dirty revision whose
   snapshot waits on that writer fence.
4. Queue the primary snapshot read after the writer fence. When the source
   read completes, export/retain its completion dependency for the next
   secondary FrontLeft write.
5. Keep the storage record and both fence dependencies alive across alias
   replacement and teardown until the associated read/write operations have
   retired.

This is deliberately scoped to the audited modesetting DRI2 PRIME
CopyRegion2 writer path. The current source comment mentions a flush-callback
chain, but GLX-internal callers invoke DRI2CopyRegion directly and do not
guarantee a client-output flush. A global OS FlushCallback therefore cannot
be the sole correctness boundary. If batching is desired, it needs a separate
writer-submission boundary proven to cover every caller.

The DRI2 CopyRegion2 callback has no error return. Failure to allocate
tracking state or establish either fence direction must therefore be handled
inside the DDX path: use a proven synchronous ordering fallback, or ensure
that the Surface capability was never admitted / is suspended before an
unsynchronized write can overlap an active snapshot. It is not sufficient to
continue the copy, report Damage, and silently drop the Surface update.
This path remains unsupported until the producer fence, reverse wait, failure
handling, and all relevant FrontLeft writers are implemented and tested.

Other DDX, EXA, video, DRI3, GLX, and vendor-private writer paths remain
subject to the same two-sided requirement. The direct-writer admission hooks
in §3.2.7 prevent new client-visible writable exports while storage is
PROTECTED; they do not replace the ordering contract for server-mediated
writes or shared aliases.

This section refines the provisional source-revision and storage-record
proposals above. It does not assign wire fields, opcodes, or public revision
identifiers and does not authorize an Xserver implementation before the
backend capability and lifecycle requirements are satisfied.


### 3.2.9.5. GLAMOR native-fence integration and synchronous fallback

The current Xserver GLAMOR implementation provides a usable producer-side
native-fence export primitive, but it does not yet provide the corresponding
general destination-context wait operation required by §3.2.9.4.

**Existing producer-side support.** On
`feature/hdr-color-management` at
`6c73a1d1bea22690c9c39db16de43a8fbc04df1a`:

- `glamor_egl_flush_fence_fd()` creates an
  `EGL_SYNC_NATIVE_FENCE_ANDROID`, calls `glFlush()`, and returns a
  duplicated sync-file FD. It is enabled when the EGL display advertises
  `EGL_ANDROID_native_fence_sync` and `EGL_KHR_fence_sync`.
- `glamor_finish()` makes the screen's GLAMOR context current and calls
  `glFinish()`. This is an existing synchronous queue-drain primitive.
- The modesetting module already resolves both functions into its private
  GLAMOR function table. They are internal module interfaces, not public
  protocol ABI.
- The existing DRI3 syncobj implementation can import a sync-file FD into a
  DRM syncobj timeline and has a CPU-poll fallback. That implementation is
  tied to the DRI3 syncobj object/point lifecycle; it does not enqueue a wait
  into an arbitrary GLAMOR rendering context and is not itself the IRIS
  source-queue synchronization API.

The inspected GLAMOR tree has no general native-fence import plus
destination-context wait helper. In particular, producer-side fence export
alone does not satisfy the reverse dependency.

**Candidate asynchronous destination wait.** A server-internal helper such
as `glamor_egl_wait_fence_fd(screen, fd)` MAY provide the other half:

1. The helper takes ownership of one valid sync-file FD and makes the target
   screen's GLAMOR EGL context current.
2. If the EGL display supports
   `EGL_ANDROID_native_fence_sync`,
   `EGL_KHR_fence_sync`, and `EGL_KHR_wait_sync`, import the FD as an
   `EGL_SYNC_NATIVE_FENCE_ANDROID` and enqueue `eglWaitSyncKHR()` in the
   target context before subsequent GL commands.
3. Destroy the EGL sync object after the wait has been enqueued. The wait
   orders later commands in that context; it does not require the CPU to wait
   for the fence to signal.
4. If the extension set is unavailable, the import fails, or the server-side
   wait fails, fall back to waiting for the sync-file FD on the CPU before
   returning. Retry interrupted polling; an error or invalid FD MUST NOT be
   treated as a completed dependency.
5. The helper must define and enforce FD ownership on every path. Because a
   successful EGL native-fence import transfers ownership of its FD to EGL,
   retain a duplicate for the CPU fallback until the EGL wait has succeeded.
   Close all owned descriptors and destroy any created EGL sync object on
   every path.

Native-fence import support is per EGLDisplay and must be probed at runtime.
The implementation MUST NOT assume that an FD exported by a different
EGLDisplay or physical GPU can be imported for a server-side wait. The sync-file CPU wait is the cross-device fallback for this internal
server-side source-writer dependency only. It is not a fallback for the
compositor's public ReleaseBuffer consumer fence: that handoff remains governed
by §3.2.6 and still requires a verified GPU-side wait before reusing a
published allocation. A failed asynchronous wait must not silently become an
unordered command submission.

The helper is an internal GLAMOR/modesetting interface. It does not expose
DRM handles, EGL objects, sync-file FDs, or driver-specific identifiers in
the IRIS wire protocol.

**Synchronous correctness baseline.** The initial implementation MAY use
the existing `glamor_finish()` primitive instead of native-fence transport,
but only for a backing that is currently protected by an active IRIS Surface.
It must not add unconditional `glFinish()` calls to ordinary DRI2 traffic:

- Before a secondary-context writer modifies a protected backing that may
  still be sampled by a primary-context snapshot read, finish the primary
  GLAMOR context. This retires the snapshot read before the write is queued.
- Queue the secondary-context CopyArea operation, then finish the secondary
  GLAMOR context before the DRI2 callback returns. This ensures that the
  writer is complete before a later primary-context snapshot can read it.
- Every writer path admitted for that protected backing must participate in
  the same rule. A path that cannot be intercepted or ordered makes that
  backing ineligible for Surface publication; DRI2-only coverage must not be
  presented as general Pixmap write exclusion.
- This is deliberately blocking and may reduce throughput, but it supplies
  both dependency directions without relying on an OS FlushCallback or on
  client-output flushing. The native-fence path can replace each blocking
  boundary only after its ordering and failure semantics are proven.

  
**Modesetting DRI2 call-site mapping.** The current DRI2 call chain provides
the screen identities needed for the conservative fallback on its FrontLeft
PRIME path. Generic `dri2_copy_region()` invokes the secondary screen's
`CopyRegion2` callback while passing the original primary-screen drawable.
When the destination is FrontLeft and the drawable belongs to another screen,
`ms_dri2_copy_region2()` calls `DRI2UpdatePrime()`; that returns the
secondary alias created by `PixmapShareToSecondary()`. The callback therefore
has both the primary screen (`drawable->pScreen`) and secondary screen
(`screen`), as well as the shared destination alias. For an active Surface
on that Window, the primary context can be drained before writing the alias,
and the secondary context can be drained after queuing CopyArea. This mapping
is specific to the audited FrontLeft PRIME branch; it does not prove that
other DRI2 attachments, page-flip paths, DRI3, EXA, video, or vendor-private
writers obey the same contract.

**Primary/secondary DDX capability gate.** The fact that the DRI2 callback
has both Screen pointers does not prove that both screens expose a GLAMOR
queue-drain operation. The inspected `ms->glamor.finish` pointer belongs to
the modesetting screen's private module table. The synchronous baseline is
therefore valid only when both the primary source screen and secondary writer
screen expose a supported queue-drain operation for their respective
contexts. A mixed-DDX PRIME configuration must not call the secondary
screen's GLAMOR function on a primary Screen that has no GLAMOR context.
Until a generic, validated per-Screen synchronization hook exists, the
initial Surface capability must be rejected when either side cannot provide
the required operation. This intentionally keeps proprietary or otherwise
unrecognized DDX drivers outside the HDR path without changing their ABI.

**Page-flip exclusion for redirected Windows.** The inspected modesetting
DRI2 path selects page flipping only when `can_flip()` succeeds. That path
requires `DRI2CanFlip(draw)`, which in turn requires the Window to use the
screen's root Pixmap and to cover the root exactly. A Composite-redirected
Window with its own redirected backing Pixmap does not meet that condition;
its DRI2 front-buffer update therefore follows the CopyRegion2/blit path
rather than the full-screen page-flip path. This is useful evidence for the
initial redirected-Window profile, but it does not cover root-window
publication or other DDX/DRI3 writers. Root-window Surfaces and any path that
can replace the source backing by exchange/flip remain unsupported until
their storage-generation and write-ordering behavior is specified.

The modesetting DRI2 `CopyRegion2` callback returns `void`. If a required
wait cannot be established, the implementation must use the synchronous
fallback before allowing the copy to proceed, or keep the affected Surface
capability disabled. It must not continue an unsynchronized copy and report
Damage as though the source revision were safely captured.

This section records implementation feasibility and a conservative backend
strategy only. It does not authorize a wire-ABI change or claim that the
current Xserver implements either the asynchronous wait helper or the
synchronous Surface ordering hooks.


### 3.2.9.6. Present copy ordering for redirected Windows

The audited Present copy path is a same-Screen writer and therefore has
different synchronization requirements from the DRI2 PRIME secondary-context
writer described in §3.2.9.5.

- Generic `present_copy_region()` performs the update with `CopyArea` into
  the target Window drawable. The operation and a subsequently queued IRIS
  source-snapshot read use the same Screen's GC/GLAMOR context. Their command
  insertion order therefore supplies the writer-before-snapshot dependency;
  the snapshot read must be queued after the Present CopyArea operation.
- For DRI3 explicitly synchronized Present, `present_execute_wait()`
  defers the copy until the acquire syncobj point is signalled. After
  `present_copy_region()`, `present_execute_copy()` calls the driver's
  `flush_fenced` hook and imports the returned sync-file FD into the
  client's release syncobj. This is the client's release dependency, not an
  IRIS-owned source-revision token.
- The modesetting `ms_present_flush_fenced()` exports a sync-file FD using
  the existing `glamor_egl_flush_fence_fd()`. If export is unavailable or
  fails, it calls `glamor_finish()` before returning `-1`, which means
  the copy has already completed. This confirms an existing producer-fence
  plus synchronous-fallback pattern, but does not add a generic EGL
  destination-context wait helper.
- The generic Present flip check explicitly rejects a Composite-redirected
  Window when its `GetWindowPixmap()` is neither the screen Pixmap nor the
  current/pending Present flip Pixmap. Thus the initial redirected-Window
  Surface profile follows the CopyArea path rather than a Present pageflip
  or backing-Pixmap exchange path. Root/unredirected Window presentation is
  outside this profile.

The ordinary Present CopyArea fallback does not preserve FP16 Image
Description semantics. It MUST NOT be used to update an IRIS FP16 Surface.
Present to such a Window remains unsupported until an IRIS-aware Present
copy operation is defined. Once such an operation exists, if it queues its
source read/write work on the same Screen GLAMOR context as the IRIS snapshot
read, normal queue ordering is sufficient; a cross-context fence is needed
only if the implementation moves either operation to another context/queue.

This is an implementation-path audit, not a wire-ABI decision.


### 3.2.9.7. Modesetting PRIME dirty-update path

The modesetting `redisplay_dirty()` path was inspected to distinguish it
from the DRI2 PRIME storage used by the initial Surface profile. It is the
independent RandR shared-scanout path described in §3.2.9.1; its
primary/secondary Pixmap pair is not the DRI2 FrontLeft alias:

- It calls `PixmapSyncDirtyHelper(dirty)` on the primary screen's dirty
  update path.
- For a non-GPU primary screen using GLAMOR GBM, it then calls
  `ms->glamor.finish(screen)` before allowing the secondary to process the
  damage. The source comment explicitly states that this copy must complete
  before the secondary starts copying to its own framebuffer.
- The shared-Pixmap damage notification schedules secondary presentation on
  vblank; it does not itself write the primary backing.

Because this is a separate Pixmap pair, its copy and existing
`glamor_finish()` do not establish synchronization for the DRI2 Surface
backing. It remains outside the initial Surface profile and must not be
conflated with the DRI2 FrontLeft alias. For the DRI2 Surface, the audited
cross-context writer is the secondary-screen CopyRegion2 path; same-Screen
GC/Present operations are ordered by their primary GLAMOR queue.

The resulting initial writer-path matrix is:

| Writer path | Relation to primary snapshot queue | Initial Surface treatment |
|---|---|---|
| DIX GC / supported Render operations on the same Screen | Same primary GLAMOR context | Queue ordering; unsupported FP16 operations remain rejected |
| Present CopyArea to a redirected Window | Same primary GLAMOR context | Queue ordering; ordinary CopyArea is not an FP16-preserving Present operation |
| RandR `redisplay_dirty()` scanout-sharing copy | Separate RandR shared-scanout Pixmap pair, not DRI2 Surface backing | Outside initial Surface profile; do not conflate storage |
| modesetting DRI2 FrontLeft PRIME CopyRegion2 write | Secondary GLAMOR context writes shared alias | Two-sided synchronization required |
| DRI2/Present pageflip or backing exchange | Rejected for the initial Composite-redirected Window profile | Unsupported |
| DRI3 direct writers, EXA, video, vendor-private paths | Not established by this audit | Unsupported until individually ordered/admitted |

This matrix is limited to the inspected modesetting PRIME/Present paths and
does not claim that every possible DDX or writer has been audited.

**DRI2 copy format/description admission.** The audited
`ms_dri2_copy_region2()` path implements the FrontLeft update by creating a
scratch GC and issuing `CopyArea` from the DRI2 source buffer to the shared
FrontLeft alias. For an IRIS FP16 Surface, this internal copy is subject to
the same CopyArea restrictions as a client-visible request: the source and
destination must have identical Pixel Format and Image Description, the
effective operation must be `GXcopy`, and the plane mask must cover the full
pixel. The DRI2 back buffer must therefore be explicitly associated by the
server with the same Image Description as the Surface; do not infer this
association from the Window's Visual or from equal depth/bpp alone.
  
In the inspected modesetting implementation, `ms_dri2_create_buffer2()`
has the required association point: it receives the original Window drawable,
the DRI2 attachment and format, and allocates the back-buffer Pixmap on the
secondary Screen. For an active IRIS Surface it must explicitly associate a reference
to the Surface's Image Description (and verify compatible Pixel Format) with
that new Pixmap before exporting the buffer. This is an explicit per-buffer
association, not implicit inheritance from the Window or Visual. If the DDX cannot create a correctly
typed backing, it must fail buffer creation rather than export an untyped
buffer that can later be copied into the Surface. This keeps the Image
Description association server-managed and avoids adding fields to the
public DRI2 wire buffer structure. The generic DRI2 path must validate this
before entering the void-returning DDX CopyRegion2 callback, or the Surface
must not admit that DRI2 path. It must not silently publish a generation
after an incompatible or dropped copy.

**Secondary alias metadata ownership.** The inspected
`PixmapShareToSecondary()` implementation creates a new secondary Pixmap,
sets `secondary_pixmap->primary_pixmap = primary_pixmap`, and takes a
reference on the primary Pixmap. It does not clone the primary Pixmap's
`devPrivates`. Therefore the shared alias must resolve the Surface/Image
Description association through its referenced `primary_pixmap` (or an
equivalent refcounted Surface object); it must not copy a raw private pointer
without taking a reference. The alias's primary-Pixmap reference keeps that
association alive across public resource-ID invalidation. The independently
allocated DRI2 back buffer must take its own reference to the same
Image Description at buffer creation and release it with the Pixmap.

  
**DRI2 buffer epoch and invalidation.** The inspected modesetting
`ms_dri2_buffer_private_rec` already has a reference count and retains its
Pixmap until the final buffer/swap-event reference is released. It can also
retain a reference to the IRIS Surface incarnation and the Surface epoch
captured when the DRI2 buffer is created. On unmap, redirect-owner loss,
reparenting, resize, context revocation, or backing replacement, the old
epoch must stop accepting new DRI2 writes. The DRI2 drawable's cached buffers
must be invalidated before a new epoch is admitted.

The generic DRI2 implementation already tracks `needInvalidate` and
dispatches per-client invalidation callbacks through
`DRI2InvalidateDrawable()`; `DRI2InvalidateDrawableAll()` handles all
Windows sharing a backing Pixmap but is currently file-local. On a Surface
epoch transition, IRIS must trigger this invalidation before admitting writes
in the new epoch. Expose a narrow internal invalidation entry point or
integrate the transition into an existing DRI2 lifecycle hook. Do not add
fields to `DRI2ScreenRec` solely for this purpose.

The generic `DRI2CopyRegion()` path looks up the requested source and
destination attachments in the current drawable buffer array and returns
`BadValue` if either buffer is absent. Thus synchronous DRI2 buffer
invalidation prevents a stale attachment from reaching the void-returning
DDX CopyRegion2 callback. The DDX buffer private should still retain its
captured Surface/epoch as a defensive check; it must never silently copy a
buffer from an old epoch into a new Surface generation. Outstanding
swap-event references may keep the DDX buffer private alive after client
invalidation, so its Surface and Image Description references are released
only when its private refcount reaches zero.

### 3.3. Output Color Capabilities

Output Color Capabilities describe what a display output can support and
the relevant color state currently in effect.

IRIS uses the existing RandR Output XID as the output identity. It does not
create an IRIS output resource, duplicate output enumeration, or expose
CRTC, connector, plane, or other DRM/KMS object identifiers.

The proposed interface is query-oriented:

- A client supplies a RandR Output XID to an IRIS query.
- The reply describes capabilities supported by that output separately from
  the color mode or signaling state currently configured and active.
- Output identity and topology changes continue to be owned by RandR. IRIS
  must define how clients detect that a previously queried result may be
  stale, preferably by relying on existing RandR configuration timestamps
  and notifications rather than inventing a second output-change mechanism.
- The initial HDR profile is read-only. IRIS does not configure output modes,
  select a transfer function, or control display hardware through this query
  interface.

A query result is a snapshot, not a long-lived IRIS object. Clients must not
assume that capabilities or active state remain unchanged after RandR reports
a relevant output/configuration change.

The exact capability vocabulary, active-state fields, and relationship to
RandR properties are TBD.

### 3.4. Frame Color Metadata

Frame Metadata describes color information that applies to one final composed
output frame at the presentation boundary. It is not metadata for an
individual source pixmap, window, or Image Description.

The initial use case is static HDR metadata for the final composed frame.
The proposed association is deliberately one-shot and keyed by the tuple
(client, Present window, Present serial). The client is implicit in the X11
connection and must be part of the server-side key; the wire request need not
accept a client identifier from the caller.

The current request-ordering proposal is:

1. The client issues an IRIS Attach Present Frame Metadata request naming the
   target Present window and serial and supplying the metadata.
2. On the same X11 connection, the client then issues the matching Present
   request using that window and serial.
3. The server associates the metadata only with that matching operation and
   consumes the association exactly once. It must never carry forward to a
   later operation, even if a serial value is reused.
4. If the client does not submit the matching Present request, it can cancel
   the pending association. Client disconnection also releases all pending
   associations.

This ordering uses normal X11 request ordering to avoid a race in which the
Present operation is processed before its metadata is available. An attachment
must not retroactively modify a Present request that has already been
processed. The specification must define duplicate attachments, cancellation,
serial reuse, pending-association limits, and cleanup after a rejected or
failed Present operation.

Frame Metadata describes the final composed output frame. It must not be
inferred from, or automatically copied from, any source Image Description.
The server resolves the affected output from the Present operation and its
presentation context; clients continue to identify outputs through RandR.

The exact metadata schema, units, validation rules, and unsupported-value
behavior remain TBD.

### 3.5. Separation of Color Semantics

The three high-level concepts have distinct subjects and lifetimes. Source
image interpretation additionally requires a Pixel Format to map stored
pixel values to the components described by an Image Description:

| Concept | Describes | Identity / lifetime |
| --- | --- | --- |
| Pixel Format | Mapping from stored pixel values to logical components | Reusable immutable IRIS resource |
| Image Description | Color meaning of the extracted source components | Reusable immutable IRIS resource |
| Output Color Capabilities | Supported and currently active color behavior of a display output | Existing RandR Output XID; query snapshot |
| Frame Metadata | Color metadata for one final composed output frame | One-shot association with one Present operation |

An Image Description may be referenced by image storage and may influence how
the server or compositor interprets source content. Output capabilities
describe the destination. Frame Metadata describes the particular result
being sent to that destination. None of these concepts substitutes for
another.

The protocol must preserve this separation even if a future implementation
uses one or more of them together while rendering or presenting a frame.

### 3.6. Proposed Object and Reference Model

The current model contains three reusable IRIS resource classes and three
non-resource interfaces:

- **Compositor Context resource (proposed):** allocated and owned using
  normal X11 resource rules. Creation atomically establishes the exclusive
  compositor claim for one logical X screen; failure leaves neither resource
  nor claim. The Context is the authority handle for subscriptions and
  generation acquisition. Destroying it or disconnecting its owner releases
  the claim and invalidates the XID, while already acquired leases retain
  independent internal references. The atomic create-and-claim lifecycle and
  unified-logical-screen Xinerama intent are owner-approved; the detailed
  identity and wire semantics remain provisional.
- **Image Description resource:** allocated and owned using normal X11
  resource rules. The resource is immutable after creation. In the initial
  profile, its identifier may be associated only with Pixmaps owned by the
  same client. Destroying the resource invalidates its XID and removes every
  Pixmap association that refers to it; already accepted operations may
  retain independent internal references to the immutable object until they
  finish or are cancelled.
- **Pixel Format resource:** allocated and owned using normal X11 resource
  rules. It is immutable after creation and independently reusable. Destroying
  it invalidates its XID and removes every Pixmap association that refers to
  it; already accepted operations may retain independent internal references
  until they finish or are cancelled.
- **Output query interface:** accepts a RandR Output XID and returns a
  snapshot. It does not allocate an IRIS output object or create a second
  output identity namespace.
- **Pending Frame Metadata association:** temporary server-side state keyed
  by the requesting client, Present window, and Present serial. It is
  consumed by one matching Present operation or removed by explicit
  cancellation, client disconnection, or the specified failure cleanup path.
- **Compositor-facing Surface interface:** Window-associated server state
  that publishes immutable content generations to an authorized compositor.
  It is distinct from a core Drawable, Pixmap, or Composite backing Pixmap.
  The architectural separation is decided, but its creation model, public
  identity (if any), authorization, generation events, and acquire/release
  requests remain to be specified.

This model intentionally avoids making every color-related concept an X11
resource. Only state that benefits from reuse and independent lifetime needs
an IRIS resource identifier. Output identity already exists in RandR, while
frame metadata is inherently tied to a single presentation operation. The
Surface is currently modeled as a Window-associated interface rather than a
new core Drawable or a committed client-visible XID resource; whether its
eventual protocol needs a separate IRIS resource identifier remains open.

The initial image-storage association is attached to a Pixmap and does not
introduce a separate IRIS resource for the association itself. It contains
both a Pixel Format and an Image Description. In the initial profile, the
requesting client must own the Pixmap and both referenced resources. This
avoids ambiguous lifetime and access behavior while the protocol's
cross-client resource-sharing model is unspecified. The association holds
internal references to both immutable resources. Destroying either resource
invalidates the corresponding XID and detaches the complete Pixmap
association; the other resource remains valid and may be used by other
associations. The exact rules for future cross-client sharing remain to be
specified.

## 4. Requests

This section will define each request's purpose, opcode allocation, request
length, fields, validation, reply, and errors.

### 4.1. General Requests

**TBD:** Version and capability discovery.

### 4.2. Image Description Requests

The proposed request set covers creation, querying, and destruction of
immutable Image Description resources. Creation supplies one of the defined
logical description variants and all values required by that variant. Querying
returns the same semantic description that was created; it does not return
server-selected defaults or mutable output state. A modification request is
not proposed; clients create a replacement description when semantics change.

The proposed request set also includes operations to set, query, and detach
the complete IRIS image association on a Pixmap. Setting the association
names both a Pixel Format and an Image Description. The Pixel Format
must be compatible with the Pixmap's screen, depth, and bits-per-pixel value,
and the Image Description must be valid for the component model exposed by
that format. The exact validation rules for component counts, numeric types,
and code-range semantics remain TBD.

Set and replace use the same operation. The server first validates ownership,
resource types, format/Pixmap compatibility, and the complete format/description
pair. It obtains the internal references needed by the new association before
changing the Pixmap. Only after all validation and reference acquisition
succeed does it atomically replace the old pair with the new pair. If any
validation or allocation step fails, the old association remains unchanged.
The operation never exposes an intermediate state containing only one member
of the pair.

Querying reports both resource XIDs, or an explicit untagged result.
Detaching removes the complete pair and is harmless when the Pixmap is already
untagged. In the initial profile, the requesting client must own the Pixmap
and both referenced resources. These operations are independent of Present
and do not alter the Pixmap's X11 storage format. Destroying either referenced
resource invalidates its XID and detaches the complete association from every
Pixmap that refers to it; subsequent queries of those Pixmaps report them as
untagged. Association requests and resource destruction are ordered with other
requests on the same X11 connection; a later operation that consumes the
Pixmap observes the state established by all earlier requests from that
connection. Each consuming operation snapshots the complete association when
the server accepts that operation. Any alpha-association information remains
distinct from the reusable color encoding and is not included in these
operations in the initial model.

### 4.3. Output Requests

The proposed interface is a query taking a RandR Output XID and returning
supported capabilities plus separately identified configured/active state.
It does not create an output resource and does not change RandR configuration.

Exact request and reply fields are TBD.

### 4.4. Frame Metadata Requests

The proposed interface includes:

- an Attach Present Frame Metadata request naming a Present window and serial
  and carrying the frame metadata;
- a cancellation request for a pending association that will not be used.

The attachment is scoped to the requesting client by virtue of the X11
connection. It must be issued before the matching Present request on that
connection. The matching Present operation consumes the attachment once.

Exact request names, field layouts, validation, and error behavior are TBD.

### 4.5. Compositor Context and Surface Handoff Operations

The following semantic operation sequence is the preferred design direction.
It does not assign request names, opcodes, field layouts, event numbers, or
error codes.

1. **Create Context and claim screen.** The client supplies a new Context XID
   and a selector for the logical screen. A root Window XID is the preferred
   selector because it names the actual X screen in the client's namespace
   and naturally follows the unified logical-screen model under Xinerama.
   The server validates the root, allocates and initializes the Context, and
   acquires the exclusive screen claim as one transaction. If the claim is
   already held, return failure without leaving a Context resource or claim.
   The exact selector encoding and error precedence remain TBD.
2. **Subscribe Window.** The Context owner requests publication for a Window
   on the Context's logical screen. The server verifies that the requesting
   client owns the Context and the effective Composite manual-redirection
   registration for that Window. Subscription does not create, change, or
   remove Composite redirection. The server creates the Window-associated
   Surface state only after all checks and allocations succeed.
3. **Announce generation.** When a qualifying source update has been
   transformed into a complete immutable destination, the server publishes a
   new context-wide generation number and sends a notification to the Context
   owner. The notification itself carries no FDs.
4. **Acquire generation.** The Context owner requests one exact announced
   generation. A successful response transfers the buffer descriptor and
   required FDs and returns a unique opaque lease token. The lease is created
   only if the descriptor-bearing reply is successfully published.
5. **Release lease.** After all GPU reads have completed or been ordered by a
   consumer release fence, the client releases the lease using its token.
   A no-read path uses an explicit no-use release. Releasing a lease does not
   require the Context or Window XID to remain valid.
6. **Unsubscribe or destroy Context.** Unsubscribe revokes that Window's
   Surface and all unacquired generations. Destroying the Context revokes
   every subscription and releases the screen claim. In both cases, already
   acquired leases remain independently valid until safely released or
   quarantined.

The Context resource and screen claim are committed atomically. Subscription
creation must likewise be atomic with its authorization checks and internal
state allocation. No partially authorized Surface may be observable after a
failed request. A duplicate-subscription policy, viewability requirements,
source-update triggers, exact failure/error behavior, and whether an
unsubscription operation is required in the initial profile remain TBD.

### 4.6. Request Encoding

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

The proposed lifetime rules follow the object model in Section 3.6.

### 7.1. Image Description Resources

Image Descriptions are normal client-created X11 resources. Their color
encoding is immutable after successful creation and their XIDs are destroyed
explicitly or when their owning client disconnects. Invalidating the XID and
releasing the underlying object are separate operations: destroying an Image
Description immediately makes its XID unavailable for subsequent requests
and detaches the complete Pixmap association from every Pixmap that refers to
it. A subsequent query of any such Pixmap therefore reports it as untagged.
The server must not require clients to detach all associations or wait for
queued consumers before invalidating the XID.

Each Pixmap association holds internal references to both its Image
Description and Pixel Format. Replacing or detaching the association releases
both association references; destroying the Pixmap releases its association
references. Destroying an Image Description detaches all Pixmaps that refer to
it and releases those association references. The Image Description object
itself is freed only after all association and accepted-operation references
have been released. Operations accepted before the destroy request retain
their own references and may complete or be cancelled using the immutable
description, even though its XID is no longer valid. They must not resolve
the XID again during execution.

Invalidating an XID does not reserve its numeric value until every accepted
operation has completed. If the XID is later reused for a new resource, that
resource is a distinct object. Already accepted work continues to reference
the original object by its retained internal reference and must never resolve
the reused XID or become associated with the new object.

In the initial profile, a client may set, query, or detach an association
only for Pixmaps, Image Descriptions, and Pixel Formats it owns. Cross-client
sharing and broader access checks remain future design work.

### 7.2. Pixel Format Resources

Pixel Formats are normal client-created X11 resources. Their component
mapping and numeric representation are immutable after successful creation.
Their XIDs are destroyed explicitly or when their owning client disconnects.
Invalidating the XID and releasing the underlying object are separate
operations: destroying a Pixel Format immediately makes its XID unavailable
for subsequent requests and detaches the complete Pixmap association from
every Pixmap that refers to it. A subsequent query of any such Pixmap
therefore reports it as untagged. The server must not require clients to
detach all associations or wait for queued consumers before invalidating the
XID.

Each Pixmap association holds an internal reference to its Pixel Format.
Replacing or detaching the association releases the Pixmap's reference to
the previous format; destroying the Pixmap releases its association
references. Destroying a Pixel Format detaches all Pixmaps that refer to it
and releases those association references. The Pixel Format object itself is
freed only after all association and accepted-operation references have been
released. Operations accepted before the destroy request retain their own
references and may complete or be cancelled using the immutable format, even
though its XID is no longer valid. They must not resolve the XID again during
execution.

Invalidating an XID does not reserve its numeric value until every accepted
operation has completed. If the XID is later reused for a new resource, that
resource is a distinct object. Already accepted work continues to reference
the original object by its retained internal reference and must never resolve
the reused XID or become associated with the new object.

In the initial profile, a client may set, query, or detach an association
only for Pixmaps, Pixel Format resources, and Image Description resources it
owns. Cross-client sharing and broader access checks remain future design work.

### 7.3. Output Queries

Output query results do not create resources and have no independent lifetime.
They describe the RandR Output identified by the supplied XID at query time.
Clients use RandR notifications/configuration changes to know when to query
again.

### 7.4. Pending Frame Metadata

A pending Frame Metadata association is temporary server-side state owned by
the client that issued the attachment. It is keyed by client, Present window,
and Present serial.

The association is removed exactly once when consumed by the matching Present
operation. It is also removed by explicit cancellation or client
disconnection. The specification must define cleanup when the matching
Present request is invalid, rejected, or cannot be submitted, and must bound
the number and total size of pending associations per client.

Once consumed, the association cannot be reused, including after Present
serial wraparound or reuse.

### 7.5. Queued Work

When the server accepts an operation that reads a Pixmap, it snapshots the
Pixmap's complete IRIS image association (Pixel Format and Image Description)
for that operation. Acceptance means that request validation has succeeded
and the server has committed the operation to execution or a queue; it is not
merely receipt of request bytes and does not wait until a GPU job begins. The
snapshot must be taken before the operation can be dispatched asynchronously.

The accepted operation retains the Pixmap storage/reference needed to read
the submitted content and internal references to both immutable association
resources until it completes or is cancelled. If the Pixmap is untagged at
acceptance, the operation retains that untagged interpretation. A later
replacement, detach, or destruction of either resource's XID affects only
operations accepted after that state change; it must not retroactively change
the interpretation of work already accepted by the server. Destroying either
resource XID also detaches all Pixmap associations that refer to it, but does
not revoke references held by already accepted operations. The operation
must use its snapshot and retained references; it must never resolve the
original resource XIDs again during execution.

Destroying a Pixmap invalidates its public XID and removes its current
association, but does not require the server to wait for already accepted
consumers. Those consumers retain the Pixmap storage and association objects
they need until completion or cancellation. Reuse of the Pixmap's numeric XID
creates a distinct resource and must not redirect an older operation to the
new Pixmap.

This rule applies to Present operations and to asynchronous rendering or
other server-side operations that consume Pixmap content. A synchronous
operation may release its temporary references when the request has finished.
Frame Metadata has its own one-shot lifetime and is retained independently
until its matching Present operation completes or is cancelled. Destroying a
client-visible resource, replacing a Pixmap association, or detaching it must
not cause use-after-free or retroactively alter the semantics of queued work.

Cross-client resource sharing, exact failure cleanup for each asynchronous
consumer, and the cancellation points at which references are released remain
TBD.

## 8. Present Integration

This section specifies only the IRIS functionality that is intrinsically tied
to presentation. Other IRIS functionality remains usable without Present.

The initial frame-metadata design must ensure that metadata is associated
unambiguously with the corresponding Present request/frame and is applied at
the presentation boundary together with that frame. A failure to validate or
submit the metadata-bearing presentation must not silently degrade into an
untagged presentation.

The proposed metadata attachment is submitted before the matching Present
request on the same connection. The server matches by the requesting client,
window, and serial, then consumes the association once.

The initial HDR implementation must apply the metadata at the presentation
boundary together with the corresponding frame. If validation or submission
of a metadata-bearing presentation fails, the server must not silently
continue by presenting that frame as untagged or by taking an unapproved
fallback path.

The required Present version, exact failure semantics, completion/idle
interaction, and cancellation behavior are TBD.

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
static metadata associated with a specific Present operation. It does not
require the full Image Description resource model or image-storage association
to be implemented in the first milestone. Those facilities remain part of
the general Iris architecture and must not be designed in a way that prevents
their later addition.

Full ICC profile management, general-purpose color transforms, calibration,
3D LUT control, and comprehensive YUV color management are outside this
initial profile.

**TBD:** Exact mandatory features, optional features, and conformance tests.

## 13. Wire Protocol Reference

This section will contain the final normative request, reply, event, and error
tables after the protocol model and encodings have been agreed.

No wire opcodes, event numbers, error numbers, resource types, or numeric
field encodings are assigned by this skeleton.

## 14. Revision History

Record specification revisions and the protocol changes introduced by each
revision.
