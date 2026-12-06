# xmip-core-transport-dicom

Digital Imaging and Communications in Medicine (DICOM) storage, PS3.7 and PS3.8, over its upper layer on the Transmission Control Protocol (TCP): one C-STORE's data set is one Stream, the Service-Object Pair (SOP) class and instance and the two application entity (AE) titles beside it. A Receive Location is the storage service class provider (SCP), listening, `0.0.0.0:104` the standard port; a Send Location is the service class user (SCU), which opens an association, stores one data set and releases. A technology of [xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

A Receive Location answers to its title, accepts the one presentation context in implicit value representation little endian, and takes the store; a title it does not answer to is rejected, and a peer not speaking DICOM is aborted. The data set is carried whole and unread: what a modality encoded is what the archive receives, and reading its elements is a contract technology's work. A target is `dicom://host:104?called=ARCHIVE`, or a bare `host:port` calling the configured title; the origin URI carries what the association and the command knew, `dicom://peer?calling=MODALITY&called=XMIP&sop-class=…&sop-instance=…`.

A Receive Location keeps the listener its open binds (`Configured::listening`) and the associations opened on it (`transport::serving::Serving`): a peer that connects between two receives is queued and taken by the next. An association's opening, its request answered and its command read, is one turn, bounded whole by the node's `[tuning] receive_turn`, so an SCU that sends part of its request and stops is turned away and audited, and the next association is served; its data set is read off the association as the runtime asks, outside the turn (`src/association.rs`; ADR-0018, amendment 2026-11-14).

## Acknowledgement

The SCU waits for the C-STORE-RSP, so it is answered after the whole receive cycle:

- **Accepted**: status success, and the release follows.
- **Refused**: a failure the SCU does not store again. `0x0124`, Refused: Not Authorized (PS3.7 Annex C.5), for a sender not identified or not permitted; `0xC000`, Error: Cannot Understand (PS3.4 Table B.2-1), for content refused.
- **Failed**: `0xA700`, Refused: Out of Resources (PS3.4 Table B.2-1), which tells the SCU the store may succeed when sent again.

An association dropped without a verdict closes unanswered, and the SCU stores again. The data set is read off the association as the runtime asks, protocol data unit (PDU) by PDU, never gathered whole in memory. A send answered with an `0xA7xx` status fails as retryable, any other failure as permanent.

## Security

- **The wire.** In the clear, both ways. A Receive Location listens without the node's guard (open problem 196).
- **What it presents.** Its AE title, `title`, as the calling title, and the called one: names, no secret. A Location naming a secret is refused as its node starts.
- **Not spoken yet.** Transport Layer Security (TLS), DICOM's Secure Transport Connection Profiles (PS3.15 Annex B; open problem 278).

## The declaration

`src/declaration.rs` declares the settings and the scheme `dicom`, which `Configured` reads; the crate builds with its `declaration` feature alone, as the capability's guide says: [The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration). The default SOP class and PDU length, `SECONDARY_CAPTURE` and `DEFAULT_MAX_PDU`, are declared there, and the code reads them from there.

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `title` | both | optional, `XMIP` | this side's AE title, answered to and called from |
| `called` | send | optional, `ANY-SCP` | the called AE title, unless a target names one |
| `sop_class` | send | Secondary Capture Image Storage | the SOP class a store goes under, by its unique identifier |
| `max_pdu` | both | 16384 | the largest PDU accepted, offered when associating |
| `timeout` | both | optional | the wait on a peer stopped mid-association, unbounded by default |

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
