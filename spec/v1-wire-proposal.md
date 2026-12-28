<!-- SPDX-License-Identifier: X11 OR AGPL-3.0-or-later -->
<!-- Copyright (C) 2026 Enrico Weigelt, metux IT consult <info@metux.net> -->

# IRIS v1 client protocol contract — design proposal

**Status: proposal for owner and protocol review. Not a wire-ABI definition.**

This document consolidates owner-approved semantic decisions into a proposed
client-facing operation model. It deliberately does not assign opcodes, event
numbers, error numbers, resource type codes, enum numeric values, or generated
binding layouts. Those require a separate wire-schema review.

The normative working references are:

- `spec/irisproto.md` — protocol model and implementation constraints.
- `metux/wormhole-0:master/decisions/2026-11-30--hdr-versioned-output-configuration-api.md`.
- `metux/wormhole-0:master/decisions/2026-12-01--hdr-final-frame-metadata-authority.md`.
- `metux/wormhole-0:master/decisions/2026-12-01--hdr-present-metadata-association-direction.md`.
- `metux/wormhole-0:master/decisions/2026-12-09--iris-two-phase-buffer-handoff-v1-architecture.md`.
- `metux/wormhole-0:master/X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md`,
  especially §§30.15, 30.45–30.54.

Where this proposal goes beyond those decisions, it is explicitly marked
**candidate** or **open**. It must not be used to implement an interoperable
client or server until the wire contract is approved.

## 1. Design goals and boundaries

IRIS is one X11 extension with independently discoverable feature groups. It
must keep these subjects distinct:

1. source-image color semantics;
2. destination output capabilities and persistent output configuration;
3. final composed-frame metadata for one Present operation;
4. compositor-facing transformed-buffer handoff.

The extension reuses existing X11 resource ownership and RandR Output XIDs.
It does not create a second output identity namespace, expose DRM/KMS object
IDs, or alter the Composite or Present wire protocols.

The server-side transform and compositor-handoff architecture is independent
of a particular rendering API. DRI3/Xtrans is the existing FD transport
contract, not a new IRIS-specific framing protocol.

## 2. Feature profiles

A server must advertise each feature only when the complete corresponding
server/backend path is usable. Extension discovery or an isolated EGL/DRM
capability is not sufficient.

| Feature group | Proposed v1 role | Dependency |
|---|---|---|
| Core discovery | Version and per-screen feature discovery | Core X11 only |
| Output query | Read output color capabilities and active/requested state | RandR Output identity |
| Output configuration | Typed color-specific output configuration transactions | RandR output + backend atomic commit |
| Present metadata | Attach static final-frame metadata to one PresentPixmap | Present + authorized compositor role + direct atomic flip |
| Compositor handoff | Publish/acquire/release immutable transformed generations | Composite redirection + FD-capable local transport + both fence directions |
| Source descriptions | Immutable source color descriptions and storage association | Independent of Present; broader semantics still being specified |

**Initial HDR milestone:** output capability query and static final-frame
metadata are the minimum presentation-facing scope. The owner-approved
output-configuration API direction belongs to the same extension, but whether
SetOutputConfiguration is mandatory in the first deployable profile remains
open. The compositor handoff is a separate capability group and must not be
implicitly enabled by merely advertising HDR output support.

The full Image Description and Pixel Format resource model is not required by
the first HDR milestone. It remains a planned part of IRIS and must not be
made impossible by the initial profile.

## 3. Discovery and versioning

### 3.1 Extension discovery

Clients first use the core X11 extension-discovery mechanism for the extension
name `IRIS`. The extension is not present merely because a server supports
HDR through a private driver path.

A preliminary collision audit of the current XLibre xserver extension
registrations and the packaged xorgproto header/protocol set found no existing
extension with the exact name `IRIS`. This is not a global reservation or a
complete audit of third-party/proprietary modules. Repeat the exact,
case-sensitive audit before the first stable release and record the sources
and revisions checked.

### 3.2 Version negotiation — candidate

Candidate operation: `QueryVersion(client_major, client_minor)`.

The reply reports the server-supported major/minor version. If the major
versions match, the selected minor version is the lower of the client and
server minor versions. A major-version mismatch means there is no compatible
request set: the client must not issue IRIS feature requests, and the server
rejects them for that connection. Extension discovery still reports IRIS as
present; presence is not proof of protocol compatibility or feature support.

Minor versions are additive only. Existing request fields and semantics must
not change incompatibly within a major version. New functionality is introduced
through independently discoverable feature groups. The exact reply fields and
mismatch error/status remain open.

The initial public version number is not assigned. Use 1.0 only after the
operation set and encoding are reviewed.

### 3.3 Capability discovery — candidate

Candidate operation: `QueryScreenCapabilities(root)`.

Capabilities are queried for a logical screen identified by its root
Window. The reply contains a bounded list of independently versioned feature
records, not one all-or-nothing HDR bit. Candidate groups are output query,
output configuration, static Present metadata, compositor buffer handoff and
later source-description resources. A normal X screen maps to one ScreenRec.
PanoramiX/Xinerama handoff is an optional v1 feature group, not a v1
conformance requirement; a server may omit it entirely. Until the complete
all-screen implementation described in §6.1 exists, a PanoramiX logical
screen must report compositor handoff as unsupported and reject CreateContext.

Recommendation: encode the list as length-delimited typed records. Each
record carries a stable feature identifier, feature major/minor version,
flags and a bounded feature-specific payload; records are four-byte aligned
with zero padding. Numeric identifiers and exact record header remain open.

Capability is end-to-end and connection-specific. In particular, advertise
FD handoff only if the complete backend is capable and the actual connection
supports the tested descriptor transport. A future PanoramiX/Xinerama
handoff implementation must require every participating ScreenRec to support
the complete feature, and the same compositor must own manual redirection on
every physical root and every physical Window replica. The logical Surface
and each Generation are all-screen groups: acquisition and release are
all-or-nothing, never a successful subset. A failure before any FD
publication rolls back every member; once any FD may have escaped, the
entire logical Generation is quarantined. No partial Surface, Generation,
Lease or presentation may be exposed. Exact capability/root mapping and
cross-CRTC presentation guarantees remain future review items. A server
without this complete optional implementation reports handoff unsupported
and rejects Context creation in PanoramiX mode. A server must not expose raw DRM
property IDs, FourCC values as color-space identifiers, or kernel-private
enum values.

## 4. Output capabilities and configuration

### 4.1 Output identity and query

All output operations take an existing RandR Output XID. IRIS does not create
an output resource or duplicate RandR enumeration.

Candidate operation: `QueryOutputCapabilities(output)`.

The reply distinguishes sink capabilities discovered from the sink from
configurations the complete active server/DDX/backend can actually use. It
also reports a capability generation so clients can detect a changed
snapshot. The generation changes when relevant sink/backend capability
inputs change; RandR remains authoritative for output identity, topology,
geometry, modes and change notifications.

Candidate query results include supported colorspaces, EOTFs and component
depths, plus the currently effective output state only where that state is
authoritatively known. A capability query never promises that a particular
configuration is currently selected.

### 4.2 Persistent output configuration

Owner-approved API direction: typed, versioned color-specific configuration
requests in IRIS. Do not implement this by writing generic RandR properties
or by exposing raw DRM property IDs.

Conceptual operations:

- `GetOutputConfiguration(output)`: report requested, pending and
  successfully committed/effective state distinctly, together with a
  configuration generation.
- `SetOutputConfiguration(output, expected_generation, configuration)`:
  submit one typed color-specific transaction using optimistic concurrency.

A Set operation validates against the current RandR mode, sink capabilities
and complete active backend. A stale expected generation fails without
changing state. The operation returns a transaction identifier and reports
accepted/pending separately from committed. Completion is reported by an
event or a transaction-status query; the X server must not block waiting for
scanout completion.

The Set feature is advertised only when the complete backend can validate and
atomically commit the requested state. A server may support Query/Get while
not advertising Set. On validation or commit failure, the prior committed
configuration remains effective. Exact fields, enum values, units, generation
width, authorization and completion mechanism remain open.

Mode timing remains in RandR. Candidate configuration fields include output
colorspace, EOTF and component depth. Persistent output configuration is not
frame metadata; there is no mutable per-output “current frame metadata” setter.

## 5. Static final-frame metadata and Present

### 5.1 Authority and value

When a compositor has explicitly negotiated the color-managed handoff, that
compositor is the authority for metadata describing the complete final
composed frame after spatial composition and compositor-owned tone/gamut
mapping. The Xserver validates the value and binds it to the physical
presentation. Source-window metadata and sink EDID capabilities are not
substitutes.

Without a negotiated color-managed compositor, the server may supply
final-frame metadata only if its own output path owns and can determine the
final frame semantics. Otherwise it must use a safe non-HDR signaling path.

Dynamic metadata is outside v1.

### 5.2 Metadata value — candidate

The proposed bounded v1 value is CTA-861 static metadata Type 1, represented
by IRIS-owned fields rather than by copying a Linux DRM structure into the
public ABI.

Candidate semantic fields:

- EOTF: traditional SDR gamma, traditional HDR gamma, SMPTE ST 2084 (PQ),
  or BT.2100 HLG;
- static metadata descriptor: Type 1 only;
- three CIE 1931 mastering-display RGB primary xy pairs;
- mastering-display white-point xy pair;
- maximum and minimum mastering-display luminance;
- MaxCLL and MaxFALL.

Candidate fixed-point representation, pending owner approval:

| Field | Candidate wire type | Candidate units |
|---|---|---|
| CIE 1931 x/y coordinates | CARD16 | 1/50000 |
| Maximum mastering luminance | CARD16 | cd/m² |
| Minimum mastering luminance | CARD16 | 0.0001 cd/m² |
| MaxCLL and MaxFALL | CARD16 | cd/m² |
| EOTF and descriptor | extension-defined enums | numeric values TBD |

The wire value must be independent of Linux UAPI structure layout. Zero/unknown
semantics, coordinate/range validation, cross-field constraints and whether
metadata EOTF must match committed output configuration remain open.

### 5.3 One-shot Present association

Owner-approved direction: use a separate IRIS companion request, conceptually
named `AttachPresentFrameMetadata(window, present_serial, metadata)`. Do not
change the Present wire protocol.

The server derives the sending Client from the X connection. The request
arms exactly one pending record per client. The next PresentPixmap on that
connection must match both Window and exact CARD32 Present serial:

- a match consumes the metadata exactly once;
- a mismatch fails closed and discards the pending record;
- a second attachment while one is armed is rejected;
- client disconnect and target Window destruction clear pending state;
- if the matching Present request fails validation or scheduling, consumed
  metadata is released and cannot be reused;
- after pairing, the metadata is owned by the server's unique internal
  Present event/frame identity, never by the client serial as a long-lived key.

The client must not arm metadata for an arbitrary later Present or silently
reuse it. The next PresentPixmap must match both Window and serial; a mismatch
fails that Present and discards the pending record. A second attachment while
one is armed is rejected without replacing the first. Client disconnect and
target Window destruction clear pending state.

**Recommended v1 addition:**
`CancelPresentFrameMetadata(window, present_serial)` clears the pending record
only when both fields match. It is useful when the compositor abandons a frame
after attaching metadata but before submitting PresentPixmap. Cancellation is
ordered on the same connection: if it precedes Present, the metadata is
disarmed and a later Present is an ordinary non-metadata Present; if Present
has already consumed the record, cancellation fails without changing the
presented frame. A mismatched cancellation must not clear another pending
association.

The wire contract must also close an asynchronous-error race: if Attach is
rejected but the client has already queued PresentPixmap, that Present must
not silently proceed as an untagged frame. Candidate safe designs are a
reply-bearing Attach whose success the client must observe before Present, or
a server-side rejected/tombstone state that makes the next Present fail
closed. The latter avoids a per-frame round trip but needs explicit cleanup
and cancellation semantics. This choice remains open for review.

The compositor role uses the owner-approved server-side Composite manual
root-subwindow ownership policy in §11.3. A normal application must not be able
to submit final composed-frame metadata on behalf of the compositor.

### 5.4 Fail-closed v1 presentation boundary

The owner-approved v1 boundary is:

- exactly one active CRTC;
- existing eligible direct-flip path only;
- atomic KMS required;
- commit-time revalidation of the one-active-CRTC condition;
- multiple cloned connectors on that one CRTC may be eligible when one atomic
  commit applies the framebuffer and metadata consistently;
- copy-only and TearFree fake-flip paths are not eligible;
- no fallback to an untagged copy after metadata-bearing validation or
  submission fails;
- ordinary non-metadata Present/copy/TearFree behavior remains unchanged.

The metadata blob and framebuffer/plane state must be committed in the same
atomic KMS request. A userspace queue-abort notification is not proof that
KMS did not accept or complete a flip and must not cause premature release.

## 6. Compositor buffer handoff

This feature group implements the owner-approved two-phase Context/Surface/
Generation/Lease architecture. It is independent of the Present metadata
companion request.

### 6.1 Context and Surface

Conceptual operations:

- `CreateContext(context, root)`: the client supplies a fresh Context XID.
  The server authorizes the compositor, allocates the client-owned Context
  resource and claims the ordinary ScreenRec identified by root atomically.
  The reply returns a non-reused CARD64 Context epoch.
- `DestroyContext(context, epoch)`: stop publication/acquisition and release
  the screen claim immediately. Existing Leases remain independently
  releasable using their epoch and Lease token.
- `SubscribeWindow(context, epoch, window)`: subscribe a Window on that
  ScreenRec after checking that the same client owns Composite manual
  redirection for that exact Window. The reply returns a non-reused CARD64
  Surface-incarnation token.
- `UnsubscribeWindow(context, epoch, window, surface)`: revoke unacquired
  generations for that exact Surface incarnation.

A Surface is server-managed Window-associated state, not a core Drawable,
Pixmap, Composite backing Pixmap or independently named public XID. Its
opaque CARD64 incarnation token is only a generation/lifetime discriminator;
it does not create another X resource namespace. Re-subscribing the same
Window creates a new token. The Context epoch changes whenever the Context is
recreated, even if the client reuses its XID.

The screen-wide Context claim is the exclusive compositor authority
boundary. Its authorization policy is owner-approved: the creating client
must own manual Composite redirection of the logical screen's root
subwindows. When Composite Xinerama routing is active, it must own manual
subwindow redirection on every physical root participating in that logical
screen. If PanoramiX is active without Composite multi-screen routing, the
server fails closed. Context creation and the logical-screen claim are
atomic; a missing owner on any required root must not leave a Context resource
or partial claim behind.

Voluntary root unredirect, destruction of the owning Composite redirect
resource, or client disconnect immediately releases the Context claim.
Already-issued Leases retain their independent quarantine/release lifetime.
Every Surface additionally requires manual Composite redirection ownership
for its exact Window, checked at subscription and revalidated together with
root ownership before acquisition. IRIS never creates, changes or removes
Composite redirection. PID, process name, Window properties,
`_NET_WM_CM_Sn`, and generic XSecurity trust are not authorization.

PanoramiX/Xinerama handoff is optional in v1 and is not required for v1
conformance. A server may omit it entirely. The current implementation does
not provide a logical multi-screen Surface/Generation/Lease group, so the
server must report handoff unsupported and reject Context creation whenever
PanoramiX is enabled. Aggregated manual redirect ownership on all physical
roots is necessary but does not make the current single-ScreenRec Surface
model safe.

If this optional feature is implemented later, it must cover every
participating physical ScreenRec and every physical replica of the logical
Window. One logical Surface has one client-visible identity and each logical
Generation is a deterministic all-screen bundle of physical members.
Snapshot publication, AcquireBuffer and ReleaseBuffer are all-or-nothing.
A pre-publication failure rolls back every reservation; if any FD may have
escaped, the entire logical Generation is quarantined. No partial member set
may be advertised, acquired or presented. Per-Screen output transforms may
differ while source color semantics remain common. The protocol makes no
implicit promise of synchronized latching across independent CRTCs; any
stronger presentation guarantee must be specified before this optional
feature is advertised. Exact capability-query and root-to-ScreenRec mapping
also remain future review items. Ordinary multiple RandR outputs on one
ScreenRec remain one shared output-independent Surface.

UnsubscribeWindow is recommended as a v1 operation. Context is screen-wide;
requiring DestroyContext to stop one Window would unnecessarily revoke every
other subscription and release the exclusive screen claim. Its final
inclusion in the v1 request set remains an explicit wire review decision.

### 6.2 Generation notification

The owner-approved identity model has three distinct parts:

- Context epoch: a server-generated, non-reused CARD64 value returned by
  CreateContext. It distinguishes Context incarnations even if the client
  reuses the Context XID.
- Surface incarnation: a server-generated, non-reused CARD64 token returned
  by SubscribeWindow. It distinguishes successive subscriptions of the same
  Window within one Context.
- Generation: a CARD64 number strictly increasing across all subscriptions
  of one Context incarnation, not restarting for each Window.

Candidate event:
`BufferReady(context, epoch, window, surface, generation, width, height,
working_space_id, format_profile)`.

The tuple (Context XID, Context epoch, Window XID, Surface token, Generation)
identifies one exact immutable generation. The epoch and Surface token are
opaque lifetime discriminators, not XIDs or independently destroyable
resources. None may wrap or be reused during its owning lifetime.

BufferReady carries no FDs. It announces a complete immutable generation.
Events may be coalesced; the compositor may acquire the newest still-available
generation for the same Surface token. The Acquire reply carries the
authoritative storage and color-description snapshot.

Candidate invalidation/error notifications:

- `BufferInvalidated(context, epoch, window, surface, generation, reason)`
  when a particular unacquired generation is no longer available;
- `SurfaceRevoked(context, epoch, window, surface, reason)` on Window
  destruction, unredirect or explicit unsubscribe;
- `StreamError(context, epoch, window, surface, reason)` for capability
  loss, transform failure or stream shutdown.

Invalidation never revokes a generation already acquired under a Lease.
Exact CARD64 encodings, event ordering, event-mask/subscription semantics and
reason values remain open.

### 6.3 AcquireBuffer descriptor reply

Candidate operation:
`AcquireBuffer(context, epoch, window, surface, generation)`. The complete
tuple identifies the exact Context and Surface incarnations plus the immutable
generation.

It acquires one exact announced generation. A successful descriptor-bearing
reply creates a Lease only after descriptor publication succeeds.

The ordinary reply payload should describe:

- generation and newly allocated opaque Lease token;
- width, height, DRM-independent working-space identity and profile;
- alpha representation (linear, premultiplied in the v1 handoff profile);
- FourCC and modifier as storage-format values;
- plane count and object count;
- per-plane object index, stride and offset;
- producer synchronization mode.

The reply transfers DMA-BUF object FDs followed by one producer-fence FD.
The object/plane mapping permits multiple planes to refer to one object.
Descriptor order and actual FD count must be fixed in the final schema.
Partial publication is failure: no Lease is committed, all still-owned FDs
are closed, and the physical generation is quarantined rather than reused.

A stale generation returns a defined stale-generation result; the compositor
then acquires a newer BufferReady generation.

### 6.4 ReleaseBuffer

Candidate operation: `ReleaseBuffer(epoch, lease, mode)`. The opaque CARD64
Lease token is unique and never reused within the owning connection epoch. The
request uses the Context epoch, not the Context XID, so a Lease remains
releasable after Context destruction and XID reuse.

Two modes are required:

- `FENCED`: exactly one release-fence FD covering all GPU queues/contexts
  that read the generation;
- `NO_USE`: no FD, valid only if the compositor submitted no GPU read.

The server accepts a release only for the owning compositor connection and
matching Context epoch/Lease. It does not require the Context, Window or
Surface XID/token to remain live. The release fence must be imported and
ordered in the same serialized producer context/queue that will next write or
reuse the allocation. A successful reply reports that the dependency was
safely queued, not that the GPU is already idle.

Missing release, disconnect, unknown completion, failed fence import, partial
FD publication or timeout never proves completion. The allocation remains
quarantined until a backend-proven safe completion or destruction path exists.

### 6.5 FD transport

Use the established Xtrans/DIX DRI3 SCM_RIGHTS transport contract. IRIS adds no
HDR-specific FD framing, byte-marker accounting, request-bounded reads,
output barriers or parallel transport API. Preserve the existing
connection-level FD FIFO and its ownership/cleanup behavior.

- For FD-bearing requests, the client sends the descriptor group with the
  corresponding request bytes. The server request handler declares the
  expected count with `SetReqFds(client, count)` and consumes descriptors
  through `ReadFdFromClient()`, following existing DRI3 call patterns.
- For FD-bearing replies, the server queues descriptors with
  `WriteFdToClient()` immediately before emitting the corresponding reply,
  following existing DRI3 call patterns. The client receives descriptors in
  connection FIFO order and consumes the number declared by the reply's
  leading `nfd` field.
- AcquireBuffer READY replies carry DMA-BUF object descriptors followed by
  exactly one producer-fence descriptor. Thus `nfd = object_count + 1`.
  Non-READY replies carry no descriptors. ReleaseBuffer FENCED carries one
  release-fence descriptor; NO_USE carries none.
- `ClientRec.req_fds` is an expected-to-consume counter, not an independently
  measured count of descriptors received for one request. The protocol's
  declared count describes the FD list and the handler's expected consumption;
  it does not claim stronger per-request surplus-FD detection than the
  established DRI3 FIFO provides.
- Do not infer descriptor support from loopback TCP or a generic local-client
  label. Handoff is available only on connections whose selected Xtrans
  transport supports the established FD send/receive operations. Unsupported
  transports report the feature unavailable and retain legacy SDR/Composite
  behavior.
- Keep existing DRI3/SHM behavior and public Xtrans/DIX interfaces unchanged.
  Do not add HDR-only transport hardening or claim stricter framing,
  per-request ancillary validation, or recovery guarantees than DRI3 provides.

The Go client/testbed must implement the same connection-level Unix
SCM_RIGHTS FIFO model for both request and reply directions. A receive-side
FIFO is needed for AcquireBuffer reply FDs; a send-side path is needed for
ReleaseBuffer request FDs. It must preserve descriptor order, expose explicit
ownership/close semantics, and be exercised by raw Go XTS tests. Do not add
byte-offset association or request/reply marker parsing.

XCB/xcbproto and generated libxcb bindings are deferred in this phase. All
protocol experiments, client bindings and test programs for the initial
testbed are implemented in Go in `X11Libre/go-x11proto`.

Use the established DRI3 schema conventions when the Go protocol definition
is translated into the eventual wire schema: reply FD count in the first
reply data byte, ordered FD lists, and explicit CARD64 alignment. The exact
IRIS field layout and generated Go API remain subject to schema review.

The compositor handoff is advertised only when the active server backend,
the actual connection transport and the client library can all pass
descriptors and prove both producer and consumer fence directions. Partial
FD publication creates no Lease and leaves the physical generation
quarantined. A successful ReleaseBuffer means the release dependency was
safely imported and ordered before future producer writes; it does not mean
the GPU is already idle.

## 7. Image descriptions and pixel formats

Image Description and Pixel Format resources remain part of the IRIS
architecture, but are a separate feature group from the initial static
final-frame metadata path. The owner-approved v1 color-description decision
limits descriptions to parametric values and defers arbitrary ICC profiles;
it does not by itself decide whether this resource group is mandatory in the
first deployable v1 profile.

The planned model is:

- immutable, reusable Image Description resources;
- immutable, reusable Pixel Format resources;
- an atomic Pixmap association containing both resources;
- same-client ownership in the initial model;
- queued consumers retain internal references to the exact objects they
  accepted, independent of later XID destruction/reuse.

The exact mandatory description variants, numeric encodings, attachment scope,
default legacy profile, ICC transport and cross-client sharing rules remain
open. Do not add a per-window mutable property as a substitute for this
resource model without a separate decision.

## 8. Errors, bounds and failure behavior

The final protocol must define whether each failure uses a core X11 error or an
IRIS-specific error. At minimum it must distinguish:

- invalid resource/window/output;
- wrong resource type or ownership;
- unsupported feature/capability;
- invalid enum, malformed value or out-of-range field;
- stale Context or Generation;
- duplicate/mismatched Present metadata association;
- unavailable Present/direct atomic flip/single-CRTC eligibility;
- failed backend validation or atomic commit;
- invalid FD count/mode or descriptor layout;
- resource exhaustion and implementation limits.

Failure must not leave a partial resource, Context claim, subscription, Lease,
metadata association or output configuration committed. It must not silently
reinterpret HDR content as untagged SDR or claim a buffer is reusable without
completion proof.

Exact error codes, precedence, validation order, maximum request/reply sizes,
resource quotas, plane/object limits and event backpressure remain open.

## 9. Compatibility and security

- Existing core, Composite, Present and RandR wire protocols remain unchanged.
- IRIS must not expose DRM/KMS object IDs or driver-private enum values.
- All resource and request ownership is derived from the X11 connection; clients
  cannot supply a Client identity.
- Only the negotiated compositor may use compositor-handoff and final-frame
  metadata operations.
- Output configuration requires a separately defined privilege/authorization
  policy.
- Unknown optional feature identifiers may be ignored; unknown required
  semantics must fail explicitly.
- A server that lacks a feature leaves legacy SDR and Composite behavior
  unchanged and must not advertise a partially functional capability.
- FD-bearing handoff requires a connection whose selected Xtrans transport
  supports the established DRI3 FD operations and a Go client binding that
  implements the same connection-level SCM_RIGHTS FIFO contract.

## 10. Required review decisions before wire-schema work

The following must be resolved explicitly before assigning opcodes or writing
generated protocol definitions.

The compositor authorization policy in §11.3 was explicitly owner-approved
on 2026-12-27 and is no longer an open review gate. Its server implementation
is tracked in X11Libre/xserver#4572.

1. Final extension/version policy and exact QueryVersion behavior, including
   the pre-stable IRIS extension-name collision audit.
2. Capability record encoding, stable feature identifiers and per-screen plus
   per-connection capability scope.
3. Whether SetOutputConfiguration is mandatory in the first deployable
   profile, its authorization, transaction completion and generation semantics.
4. Static metadata wire fields, zero/unknown semantics, range rules and
   consistency with the committed output EOTF.
5. Attach failure acknowledgement/tombstone semantics and exact
   CancelPresentFrameMetadata behavior.
6. CARD64 Context epoch, Surface token, Generation and Lease encodings,
   event masks, coalescing and ordering.
7. Future optional PanoramiX/Xinerama support: exact capability-query and
   root-to-ScreenRec mapping, physical replica identity, and cross-CRTC
   presentation guarantees. The v1 all-screen/all-or-nothing requirement is
   owner-approved; omitting the feature entirely is conformant.
8. FD-bearing request/reply schema, descriptor order/count, limits, Go
   binding behavior and DRI3-compatible transport ownership rules.
9. Confirmation that the selected Xtrans connection supports the established
   DRI3 FD send/receive contract; no HDR-specific framing or transport API.
10. Core versus extension error mapping, precedence, validation order,
    quotas and event backpressure.
11. Inclusion of UnsubscribeWindow in the v1 request set.
12. Which Image Description and Pixel Format features are mandatory in the
    first stable IRIS version versus later optional feature groups.

After these decisions, the next deliverable should be a machine-readable
Go protocol definition, generated or hand-validated Go bindings, and raw XTS
tests in both client byte orders. XCB/xcbproto work remains deferred. No
server request handlers should be implemented against this proposal before
the schema is reviewed and approved.


## 11. Recommended v1 decision package

This section turns remaining design questions into concrete proposals for
owner review. It does not silently approve them or authorize wire-schema or
server implementation work.

### 11.1 Output configuration belongs in the v1 contract

Define QueryOutputCapabilities, GetOutputConfiguration and
SetOutputConfiguration in the v1 request model. Treat output configuration
as a separately advertised feature group. A server that cannot validate and
atomically commit the complete color-specific state advertises query/readback
only and does not advertise Set. This preserves one stable client API without
pretending every DDX can configure HDR.

Use an optimistic configuration generation: Get returns the generation;
Set supplies the generation observed by the client. A stale generation fails
without changing state. A Set reply distinguishes accepted/pending from
committed; final state is observable through a completion event or a
transaction-status query. Do not block the X server waiting for scanout
completion.

### 11.2 Present metadata cancellation and failed-attachment semantics

Keep one armed record per client. The next PresentPixmap must match its Window
and exact CARD32 serial; a mismatch fails the Present and discards the record.
A second attachment is rejected; disconnect and Window destruction clear it.

Include a CancelPresentFrameMetadata request keyed by the exact Window and
serial. It clears only the matching still-pending record and lets the
compositor abandon a frame without holding the one-per-client slot until a
future Present. Request ordering defines the race: cancellation before Present
disarms metadata; Present before cancellation consumes it and makes the
cancellation fail.

A further required decision is how an Attach validation error interacts with
a PresentPixmap already queued behind it. The protocol must never let that
Present silently become untagged. Either require a successful Attach reply
before the client submits Present, or retain a rejected tombstone that causes
the next Present to fail. Prefer the tombstone if avoiding a per-frame
round-trip is important, but review its cleanup and error semantics explicitly.

### 11.3 Compositor identity and authorization

**Owner-approved policy (2026-12-27):** the client creating the IRIS Context
must own manual Composite redirection of the logical screen's root subwindows.
This is the server-maintained identity of the compositor for v1; no separate
client-asserted role or new authorization credential is introduced.

- The claim check consults Composite's private `CompSubwindows` ownership
  state and accepts only `CompositeRedirectManual`, never automatic
  redirection.
- When Composite Xinerama routing is active, the same client must own manual
  subwindow redirection on every physical root participating in the logical
  screen. If PanoramiX is active but Composite multi-screen routing is not
  available, the server fails closed.
- Context creation and the exclusive logical-screen claim remain atomic. A
  missing owner on any physical root must fail before creating a Context
  resource or reserving the screen.
- Voluntary root unredirect, destruction of its Composite redirect resource,
  or client disconnect immediately destroys the Context and releases the
  screen claim. Already-issued Leases retain the separately approved
  quarantine/release lifetime and do not block a replacement Context claim.
- Every Surface still requires the client to own manual redirection of that
  Window. The server checks this at SubscribeWindow and rechecks both root
  ownership and per-Window ownership before AcquireBuffer.
- Do not use client PID, process name, Window properties,
  `_NET_WM_CM_Sn`, or generic XSecurity trust as authorization. The
  XSecurity source audit at Xserver master
  `93e923679f0bfda8bf37921fd46fcc65b695485d` showed that ordinary default-auth
  clients are initialized as `XSecurityClientTrusted`; that bit does not
  distinguish a compositor.

The Xserver implementation is in `X11Libre/xserver#4572`: private Composite
helpers query root-subwindow ownership across physical roots, the Composite
resource teardown hook revokes the logical Context, and
`IrisFrameGenerationPrepareAcquire()` revalidates root and Window ownership.
The Xvfb integration test covers rejection without root ownership, successful
claim by the redirect owner, immediate release on voluntary unredirect, and
replacement claim. This policy adds no public Xserver SDK API.

The authorization policy is approved; the public protocol remains a proposal.
No request opcode, event/reply layout, enum value, error number or XCB wire
binding is frozen by this decision.

### 11.4 Context-wide generation and Lease tokens

Use three separate non-reused CARD64 identities: a Context epoch returned
by CreateContext, a Surface-incarnation token returned by SubscribeWindow,
and a Generation counter strictly increasing across all subscriptions in one
Context incarnation. The public generation identity is
(Context XID, Context epoch, Window XID, Surface token, Generation). This
matches the owner-approved distinction between Context, Surface and
Generation lifetimes and prevents stale events/acquisitions after XID reuse.

Use a server-issued CARD64 Lease token unique within the owning connection
epoch. ReleaseBuffer names the Context epoch and Lease, not the Context or
Window XID, so an outstanding Lease remains releasable after Context
destruction. No identity value wraps or is reused during its validity epoch.

Recommend UnsubscribeWindow for v1: the Context claim is screen-wide, and
DestroyContext is too broad a substitute for stopping one Window stream.
Final inclusion remains an open review decision as stated in §6.1.

### 11.5 Feature discovery and errors

Use per-screen, length-delimited feature records rather than a fixed bitset.
Each record has a stable feature ID, feature version and bounded optional
payload. Unknown feature IDs are ignored by clients; clients only issue
operations for feature groups the server advertised. FD handoff capability
must additionally reflect the actual connection transport.

Prefer core X11 errors where their semantics fit (BadWindow, BadValue,
BadMatch, BadAccess and BadAlloc). Use explicit reply status values for normal
asynchronous states rather than treating expected frame races as fatal X
errors. Candidate AcquireBuffer statuses are READY, NOT_READY, STALE,
UNSUPPORTED and BACKEND_FAILED. The reply begins with CARD8 nfd; non-READY
statuses have nfd=0 and create no Lease. READY has nfd=object_count+1.
Candidate ReleaseBuffer success status QUEUED means the release wait was
imported and ordered; it does not mean GPU idle. Add IRIS error codes only
where neither a core error nor a reply status is unambiguous.

### 11.6 Initial Image Description scope

Keep Image Description and Pixel Format as an independently advertised
feature group, separate from output configuration and final-frame metadata.
The owner-approved v1 color-description decision permits parametric
descriptions only and defers arbitrary ICC profiles/CMM integration. It does
not explicitly decide whether the resource group is mandatory in the first
deployable v1 profile or optional within v1; that milestone choice remains an
owner gate and must not be silently resolved by this proposal.

If included in v1, the group must use only the approved parametric model and
must preserve explicit source semantics, component range and alpha behavior.
Do not replace it with a mutable Window property or infer source color
semantics from Visual/depth. A minimal presentation profile may expose output
capability/configuration and final-frame metadata without claiming complete
source-image color management, but its relationship to the v1 resource group
must be explicit.

### 11.7 Static metadata validation

Keep the public value independent of Linux DRM structures and restrict v1 to
CTA-861 static metadata Type 1. Candidate fixed field sequence:

- CARD8 EOTF and CARD8 static-metadata descriptor;
- three primary xy pairs and one white-point xy pair, each coordinate CARD16
  in units of 1/50000;
- maximum mastering luminance CARD16 in cd/m²;
- minimum mastering luminance CARD16 in 0.0001 cd/m²;
- MaxCLL and MaxFALL CARD16 in cd/m².

The wire sequence is defined field-by-field, not by copying a Linux UAPI
structure or compiler padding. The EOTF and descriptor values are
extension-defined enums with CTA semantics; numeric assignments remain open.
Validate chromaticity coordinates (each at most 50000 and each x+y at most
50000), luminance cross-field consistency and the relationship to the
committed output EOTF. Explicitly decide zero/unknown semantics before schema
freeze. Do not silently clamp malformed values or reinterpret unknown EOTFs.
If the compositor cannot provide valid final-frame metadata, use the
owner-approved safe non-HDR signaling path.

### 11.8 Conformance and XTS

Once the wire schema is approved, the Go XTS suite must test both client byte
orders, version mismatch, unknown feature IDs, capability absence, stale
configuration generations, atomic configuration rollback, one-shot Present
match/mismatch/duplicate/disconnect/Window-destroy cases, Context claim
authorization, context-wide generation ordering, stale acquisition, Lease
lifetime and FD publication failure. HDR execution remains behind XTS_HDR=1;
when explicitly enabled, missing capability is a failure, not a skip.

### 11.9 Optional PanoramiX/Xinerama compositor handoff

**Owner-approved decision (2026-12-28):** PanoramiX/Xinerama compositor
handoff is optional and may be omitted entirely from v1. A server that does
not implement the complete logical multi-screen path must report compositor
handoff unsupported and reject Context creation in PanoramiX mode. Root
ownership aggregated across physical roots is not sufficient.

If implemented in a later phase, support is all-screen and all-or-nothing:
every participating ScreenRec and every physical Window replica must be
supported; one client-visible logical Surface maps to a complete physical
member set; each logical Generation is one deterministic bundle; acquire and
release operate on the complete bundle. A failure before FD publication rolls
back every member. If any FD may have escaped, quarantine the entire logical
Generation. No subset support or partial publication is allowed. Per-Screen
output transforms may differ while source color semantics remain common.
No synchronized cross-CRTC latch guarantee is implied; the exact timing
contract must be decided before advertising the optional feature.

The current server implementation is explicitly fail-closed in PanoramiX
mode. The future aggregate Surface/Generation/Lease implementation, exact
capability/root mapping and cross-CRTC timing contract remain deferred.
