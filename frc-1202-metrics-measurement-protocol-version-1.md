---
FRC: "1202"
Title: Metrics Measurement Protocol Version 1
Category: Proposed Standard
Status: Draft
Editor: Johnathan Corgan
Version: 1
---

## Abstract

FIPS nodes measure how well their links work: how long a frame takes there and back, and how many get lost.
They do it without test traffic, by telling each other now and then what has arrived. This document
specifies the two reports they send for that, how the values in them are counted, and what a node can work
out from them. The same measurement is made on a link between neighbors and on a session between two distant
nodes.

## 1. Overview

In a mesh there is usually more than one way to a destination, and some links are better than others. A node
that chooses a parent in the spanning tree, or the next step for a datagram, wants to know which. The
Metrics Measurement Protocol (MMP) gives it numbers to go by. It decides nothing itself.

### 1.1 How it works

Every frame on a link already carries what is needed: a counter that goes up by one with each frame, and the
time at which it was sent, in milliseconds since the session began (FRC-1201). So the receiver can see which
frames are missing, and how evenly the others arrive. The sender cannot see any of that. From time to time
the receiver therefore sends it a report:

```text
      node A                                    node B
          | ===== frames 0, 1, 2 ... =====>       |  counts them
          | ===== frame 163, sent at 5990 ==>     |
          |                                       |  12 ms later
          | <=== ReceiverReport ================= |
          |      highest counter 163,             |
          |      160 frames received,             |
          |      last one sent at 5990,           |
          |      12 ms ago                        |
```

A now knows that four of its 164 frames have not arrived. It also knows the round-trip time: the time on its
own clock, less 5990, less the 12 ms that B had waited. The two clocks need not agree, because only A's is
used for this. From the same counts A can often tell whether a certain message has arrived (Section 5).

Both nodes do this, each for what the other sends. There is a second report, the `SenderReport`, in which a
node says what it has sent. Nothing in version 1 depends on it.

### 1.2 Where it is used

MMP measures two things in the same way:

- **A link** between two neighbors. The reports are messages of the FIPS Mesh Protocol (FMP, FRC-1201).
- **An end-to-end session** between two nodes that may be far apart. The reports are messages of the FIPS
  Session Protocol (FRC-1501), and only the two ends can read them.

This document describes it for a link. Section 7 says what is different for an end-to-end session.

| Who uses the results | For what |
| -------------------- | -------- |
| Spanning tree (FRC-1401) | Choosing a parent, by the cost of each link (Section 4.4) |
| Forwarding (FRC-1404) | Choosing between several peers for the next step, by the same cost. It may also use the loss to decide when a link is congested |
| Spanning tree and filters (FRC-1401, FRC-1402) | Finding out whether an announcement has arrived (Section 5) |
| Sessions (FRC-1501) | The round-trip time, to space their own messages |

### 1.3 Terms

*Session*, *frame*, *heartbeat*, *rekey*, *redial*, *peer*, and *to install* and *to drop a peer* are as in
FRC-1201. A session is what one handshake gives, and each rekey begins a new one, in which counters and
timestamps start again from 0. A redial is a new dial from a peer that has lost the link without restarting,
or whose address has changed.

All times are measured on a clock that only runs forward at a steady rate, as in FRC-1201. Requirement
words, data types and notation are as in FRC-0002.

## 2. What a node counts

### 2.1 Which frames

A node MUST count every frame that it receives on a link and that decrypts under the current session,
whatever is in it: a report, a heartbeat, or a message of a type it does not know. If it left some out, the
sender would take them for lost. A frame that the replay check of FRC-1201 refuses, or that is too short to
hold a message, is not counted.

After a rekey, frames of the previous session still arrive for a while. A node MUST NOT count these. Their
counters belong to another series.

The size of a frame is its whole length, from the first byte of its header to the last of its tag.

### 2.2 When counting starts again

Three kinds of values are counted, over different times:

- **Totals** run from the moment the peer was installed, across every rekey.
- **Session values** run from the last *reset*.
- **Interval values** run from the previous report of the same kind.

Until there has been a reset or a report, they too run from the moment the peer was installed.

A node MUST do a reset whenever the link gets another session. The counters, and usually the timestamps,
then start again, and that would look like loss. That is when it changes over to a new session in a rekey,
and when it moves the link to the session of another handshake (FRC-1201). The frame that makes it change
over belongs to the new session and is counted after the reset.

A reset clears the session values, the interval values of the `ReceiverReport`, and what is remembered of
the last frame. The totals go on. When a redial has replaced the link, a node MAY start everything from the
beginning instead, as for a new peer, because the old values usually describe a path that is no longer used.

## 3. The reports

### 3.1 Sending them

- A node SHOULD send a `ReceiverReport` on each link from time to time. Without them the peer cannot measure
  anything: it has no round-trip time, no loss rate, and cannot tell whether an announcement has arrived.
- A node MAY send a `SenderReport`, and MAY leave it out.

How often is its own choice. Once every few seconds is enough for the uses in Section 1.2. A node need not
send a `ReceiverReport` when nothing has arrived since the last one. Nothing tells the peer whether reports
will come. Whether the link is alive does not depend on them, but on heartbeats and other frames (FRC-1201).

### 3.2 Receiving them

A receiver MUST discard a report that is shorter than its layout. It MUST ignore the reserved bytes,
whatever is in them, and anything after the last field. A sender sets reserved bytes to 0.

All numbers are sent with the least significant byte first. A field that says *at most* stays at its largest
value when the count goes beyond it.

### 3.3 ReceiverReport

Message type `0x02`, 68 bytes from the message type on. It says what the sender of the report has received.

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  |  0x02 |        reserved       |
      +-------+-----------------------+
   4  |        highest_counter        |
      |                               |
      +-------------------------------+
  12  |    cumulative_packets_recv    |
      |                               |
      +-------------------------------+
  20  |     cumulative_bytes_recv     |
      |                               |
      +-------------------------------+
  28  |         timestamp_echo        |
      +---------------+---------------+
  32  |   dwell_time  | max_burst_loss|
      +---------------+---------------+
  36  |mean_burst_loss|    reserved   |
      +---------------+---------------+
  40  |             jitter            |
      +-------------------------------+
  44  |          ecn_ce_count         |
      +-------------------------------+
  48  |           owd_trend           |
      +-------------------------------+
  52  |        burst_loss_count       |
      +-------------------------------+
  56  |    cumulative_reorder_count   |
      +-------------------------------+
  60  |     interval_packets_recv     |
      +-------------------------------+
  64  |      interval_bytes_recv      |
      +-------------------------------+
```

| Field | Offset | Type | Counted since | Description |
| ----- | ------ | ---- | ------------- | ----------- |
| `type` | 0 | `u8` | | `0x02` |
| reserved | 1 | `bytes[3]` | | |
| `highest_counter` | 4 | `u64le` | Reset | The highest counter of any frame received. 0 if there was none |
| `cumulative_packets_recv` | 12 | `u64le` | Installed | Frames received |
| `cumulative_bytes_recv` | 20 | `u64le` | Installed | Bytes received |
| `timestamp_echo` | 28 | `u32le` | | The timestamp in the last frame received, or 0 (Section 3.5) |
| `dwell_time` | 32 | `u16le` | | Milliseconds since that frame was counted |
| `max_burst_loss` | 34 | `u16le` | Last report | The longest run of missing frames, at most 65535 (Section 3.7) |
| `mean_burst_loss` | 36 | `u16le` | Last report | Their average length times 256, rounded down, at most 65535. 0 if there was none |
| reserved | 38 | `bytes[2]` | | |
| `jitter` | 40 | `u32le` | Reset | How unevenly frames arrive, in microseconds (Section 3.6) |
| `ecn_ce_count` | 44 | `u32le` | Reset | Frames that had the flag `CE`, which means congestion on the way (FRC-1201), at most `2^32 - 1` |
| `owd_trend` | 48 | `i32le` | | Meant for the trend of the one-way delay. How it is computed is not specified, and any value may be sent |
| `burst_loss_count` | 52 | `u32le` | Last report | How many runs of missing frames there were |
| `cumulative_reorder_count` | 56 | `u32le` | Reset | Frames that came after one with a higher counter, at most `2^32 - 1` |
| `interval_packets_recv` | 60 | `u32le` | Last report | Frames received, at most `2^32 - 1` |
| `interval_bytes_recv` | 64 | `u32le` | Last report | Bytes received, at most `2^32 - 1` |

`jitter`, `owd_trend`, `interval_bytes_recv` and the three fields about runs of missing frames are for
people who watch a network. No receiver bases anything on them in version 1.

### 3.4 SenderReport

Message type `0x01`, 48 bytes from the message type on. It says what its sender has sent. A receiver MAY
ignore everything in it.

```text
        0       1       2       3
      +-------+-------+-------+-------+
   0  |  0x01 |        reserved       |
      +-------+-----------------------+
   4  |     interval_start_counter    |
      |                               |
      +-------------------------------+
  12  |      interval_end_counter     |
      |                               |
      +-------------------------------+
  20  |    interval_start_timestamp   |
      +-------------------------------+
  24  |     interval_end_timestamp    |
      +-------------------------------+
  28  |      interval_bytes_sent      |
      +-------------------------------+
  32  |    cumulative_packets_sent    |
      |                               |
      +-------------------------------+
  40  |     cumulative_bytes_sent     |
      |                               |
      +-------------------------------+
```

| Field | Offset | Type | Counted since | Description |
| ----- | ------ | ---- | ------------- | ----------- |
| `type` | 0 | `u8` | | `0x01` |
| reserved | 1 | `bytes[3]` | | |
| `interval_start_counter` | 4 | `u64le` | Last report | Counter of the first frame sent. This is normally the one with the last `SenderReport` |
| `interval_end_counter` | 12 | `u64le` | | Counter of the last frame sent before this report |
| `interval_start_timestamp` | 20 | `u32le` | Last report | Timestamp of the first frame |
| `interval_end_timestamp` | 24 | `u32le` | | Timestamp of the last frame |
| `interval_bytes_sent` | 28 | `u32le` | Last report | Bytes sent, at most `2^32 - 1` |
| `cumulative_packets_sent` | 32 | `u64le` | Installed | Frames sent |
| `cumulative_bytes_sent` | 40 | `u64le` | Installed | Bytes sent |

A rekey does not reset these values, so an interval can begin with a counter of the session before. The
counts are of frames that the node has handed on to be sent. It MAY include frames that its own system then
dropped, and MAY leave out frames that it sends only to complete a rekey.

### 3.5 The echo

`timestamp_echo` and `dwell_time` let the peer compute the round-trip time. They are about the last frame
that was counted before the report was made: the timestamp it carried, and how long ago that was.

- If there is no such frame since the last reset, both are 0.
- If it was more than 65,535 ms ago, which is more than `dwell_time` can hold, `timestamp_echo` is 0 and
  `dwell_time` is 65535.

A `timestamp_echo` of 0 always means that there is nothing to compute from, even if the frame really had the
timestamp 0. That costs one sample now and then.

On a link with several paths, the frames that count for the echo and the jitter are only those that came
over the path that the peer is using, since a mix of paths would give a meaningless result. FRC-1203 says
which those are. All other values include every frame.

### 3.6 Jitter

Jitter says how much the travel time of frames varies. It is computed as in RTP ([RFC3550], Section 6.4.1).
For each frame after the first since a reset, with `R` the time at which it was counted and `S` the
timestamp in it, both in milliseconds, and `R'` and `S'` those of the frame counted before it:

```text
D   = 1000 * ((R - R') - (S - S'))
J16 = J16 + |D| - (J16 >> 4)
```

`D` is computed modulo `2^32` and read as a signed number. `J16` is sixteen times the average, so that
little is lost in rounding. It starts at 0, needs more than 32 bits, and `jitter` is `J16 >> 4`. Each new
value counts for a sixteenth.

After a reset, a node MAY wait some seconds before it computes jitter again, since frames come unevenly
while the session changes. `jitter` is 0 until then.

### 3.7 Runs of missing frames

One frame in ten lost at random is something else than a hundred lost in a row every now and then. Three
fields describe that.

The node keeps the counter `e` that it expects next. It has none after a reset, and the first frame, with
the counter `c`, sets it to `c + 1`. For each frame after that:

1. If `c > e`, the frames from `e` to `c - 1` are missing. If no run is open, one begins. It grows by `c -
   e`, taken modulo `2^16`, to at most 65535.
2. If `c <= e`, an open run ends.
3. If `c >= e`, then `e` becomes `c + 1`.

So two gaps with one frame between them are one run. A frame that comes late was still counted as missing.
An open run also ends when a report is made.

## 4. What a node can work out

The peer sees none of what follows, only what the node does because of it. A node may do it differently, or
not at all. The quantities are defined here because other documents use them.

### 4.1 Which reports to use

A report can be overtaken by a later one, and a peer can send one although nothing has arrived since the
last. A node should use a `ReceiverReport` only if it is newer than the last one it used in this session. It
is not newer if any of `highest_counter`, `cumulative_packets_recv`, `cumulative_bytes_recv`, `ecn_ce_count`
and `cumulative_reorder_count` is lower than before, or if all five are the same.

A node should also not use a report whose `highest_counter` it has not yet sent, nor one that arrives in a
frame of the previous session, since that describes the counters of the old one.

### 4.2 Round-trip time

When a report with a `timestamp_echo` other than 0 is processed, and `now` is the timestamp the node would
put in a frame at that moment:

```text
sample = now - timestamp_echo - dwell_time
```

There is no sample if this is 0 or less. The values are used as plain numbers and not modulo `2^32`, so a
few samples are lost when the timestamp starts again from 0, after about 49 days. The *round-trip time* of
the link, SRTT (the S is for smoothed), is an average over the samples. It is kept in microseconds, so each
sample is first multiplied by 1000. It is the first sample to begin with, and then moves by an eighth of the
difference with each, as in TCP [RFC6298]:

```text
SRTT = SRTT - (SRTT >> 3) + (sample >> 3)
```

A link *has a round-trip time* from the first sample until the peer is dropped, or until a node starts
measuring from the beginning (Section 2.2).

Time that a frame or a report spends in a queue on either side before it is processed is part of the sample.

### 4.3 Loss

From two reports in the same session, a node sees how many of its frames arrived in between:

```text
sent      = highest_counter         - that of the report before
arrived   = cumulative_packets_recv - that of the report before
delivered = arrived / sent          at least 0, at most 1
loss      = 1 - delivered
```

There is no new value if `sent` is 0. Until there have been two reports, `delivered` is 1. Late frames can
make `arrived` larger than `sent`, and `delivered` is then 1 as well.

For the other direction the node does the same with its own counts of what it has received from the peer,
each time a report comes in. Below, `forward` is `delivered` for the node's own frames, and `reverse` that
for the peer's. At a reset `forward` goes back to 1. `reverse`, and the ETX of Section 4.4, keep their
values until there are two reports in the new session.

Sometimes a node uses a counter for a frame that then never leaves it, because its own system drops it. That
is not a loss on the link. A node MAY keep track of such counters and subtract them from `sent`.

### 4.4 The cost of a link

The *expected transmission count* (ETX) says how often a frame has to be sent, on average, for it and its
answer to get through:

```text
ETX = 1 / (forward * reverse)       at least 1, at most 100
```

It is 1 on a link that loses nothing, and 100 if nothing arrives. The *link cost* also counts the delay, so
that a clean but slow link costs more than a clean and fast one:

```text
cost = ETX * (1 + SRTT / 100 ms)
```

Lower is better. A link that has no round-trip time yet has the cost 1. This is not a measurement. It makes
all links equal while nothing has been measured. Beside measured links it would make the unknown one look
best, so a node should not choose a parent by it (FRC-1401).

## 5. Has an announcement arrived?

Nodes tell their neighbors their place in the spanning tree (FRC-1401) and who can be reached through them
(FRC-1402). They do so mainly when something changes. If such a message is lost, the neighbor goes on with
old information, perhaps for a long time, and nothing on the link shows it. FMP does not repeat messages,
and there is no confirmation. But the `ReceiverReport` counts every frame, and that is often enough to tell.

This section describes how to do that. A node may do it differently, as long as it meets what FRC-1401 and
FRC-1402 require about sending again. The peer does not have to do anything for it.

### 5.1 The idea

Suppose the announcement went out in the frame with counter `c`. The node takes two reports of the same
session, one from before, whose `highest_counter` is below `c`, and one from after, whose `highest_counter`
is `c` or more. If as many frames arrived between the two as were sent, all of them arrived, and the
announcement among them. If fewer arrived, one is missing. It might not be the announcement, but sending
that again does no harm.

Only frames that come late make this uncertain. A frame sent before the first report may arrive after it. It
then counts among those that arrived between the two, although it was not sent between them, and can hide a
loss. Such a frame is always counted as reordered. So the reordered frames are subtracted, to see how many
arrived for certain.

### 5.2 The calculation

With `h`, `r` and `o` for `highest_counter`, `cumulative_packets_recv` and `cumulative_reorder_count` of the
later report, and `h0`, `r0` and `o0` for those of the earlier one:

```text
sent    = h - h0
arrived = r - r0
certain = arrived - (o - o0)
```

Both reports have to pass Section 4.1. If `certain` is negative, they do not fit together, and the node
cannot tell. Otherwise:

| Result | Meaning |
| ------ | ------- |
| `certain = sent` | It has arrived |
| `arrived < sent` | Something was lost. Send it again |
| Anything else | Cannot tell |

- **In the first session** since the peer was installed it can be easier. If there is no earlier report yet,
  count from the first frame: `sent = h + 1`, `arrived = r` and `certain = r - o`. Then no frame from before
  can arrive late, and `arrived = sent` is enough to know that the announcement has arrived. The same is
  true if the earlier report shows that nothing was missing (`h0 + 1 = r0`). In a later session a report
  cannot show that, because `r` still includes the frames of the sessions before.
- This holds only if the peer's totals began with this session too. They did not if the peer kept its link
  while this node restarted or redialed. The first report that arrives, even with `highest_counter` 0, shows
  it: if its `interval_packets_recv` is not the same as `cumulative_packets_recv`, the session is treated as
  a later one.
- **After a reset** the node cannot tell any more whether an announcement from the session before has
  arrived. For one sent in the new session before any report came, the first report whose `highest_counter`
  is below `c` serves as the earlier one. If the first report is already at `c` or beyond, the node cannot
  tell.
- **A report with `highest_counter` 0** says nothing about an announcement, since 0 can also mean that
  nothing has arrived yet. The node goes on as if it had not come.
- Frames that never left the node are subtracted from `sent`, if it knows of them (Section 4.3). If the
  announcement itself was one, it is lost.

### 5.3 Sending again

Each copy has its own counter, and the node checks the last one it sent. When it cannot tell, or no report
comes, the node sends the announcement again after a while. A peer that sends no reports leaves it no other
way. FRC-1401 and FRC-1402 say how long a node has to go on.

It is a good idea to wait longer each time, up to a limit, and to do this separately for each kind of
announcement. Otherwise a link that loses many frames gets even more of them, and a peer that reports losses
could make the node send one announcement right after another.

When a peer is dropped, all this is forgotten. When it has restarted and the link stays, a node MAY forget
it as well.

## 6. What happens when a link changes

FRC-1201 lists the events that FMP reports for each peer. For measurement they mean what this table says. A
rekey is not reported as an event, but it matters here too:

| Event | What the node does |
| ----- | ------------------ |
| Established | Begins measuring, with everything at 0 |
| Lost | Forgets everything |
| Restarted | Nothing by itself. The change to the new session is a reset |
| Switched | A reset, if the link has another session now (Section 2.2) |
| Rekey | A reset, when the node changes over |

At a reset the node also forgets the last report it used. It keeps the round-trip time, because the way
between the two nodes is usually still the same.

## 7. End-to-end sessions

The two ends of an end-to-end session measure the whole path between them in the same way. A *frame* is then
a message of that session, and FRC-1501 takes the place of FRC-1201: the counter, the timestamp and the spin
bit are those of its messages. `CE` is the mark that arrived with the datagram. The differences are these:

- **It is a recommendation.** What Section 2 requires with MUST and MUST NOT is SHOULD and SHOULD NOT here.
  A message counts if it decrypts under the current keys and its inner header is valid (FRC-1501).
- **Beginning and end.** Measuring begins, and the totals start, when the session is established, and
  everything is forgotten when it ends. A rekey does not end it.
- **There is one more reset.** A session can go back to its earlier keys during a rekey, when the peer turns
  out to be using them still (FRC-1501). That is a reset, too.
- **Size.** A message that was received counts with its length after decryption, with the inner header. One
  that was sent counts with its encrypted length, which is 16 bytes more.
- **Layout.** The message type is in the header of FRC-1501 and not in the report. The report begins with
  two reserved bytes in place of the type and three reserved bytes. Everything after that is the same, two
  bytes earlier:

| Report | On a link | In a session |
| ------ | --------- | ------------ |
| `SenderReport` | Type `0x01`, 48 bytes | Type `0x11`, 46 bytes |
| `ReceiverReport` | Type `0x02`, 68 bytes | Type `0x12`, 66 bytes |

If a node does count messages of the previous keys, `highest_counter` can be one of
theirs.

Section 5 is about links only. The cost of Section 4.4 is not used for sessions.

## 8. The spin bit

The *spin bit* is one bit in each frame, `SP` in FRC-1201, and another in each message of a session
(FRC-1501). It lets someone who watches the frames estimate the round-trip time without any report. For
that, one side sends back the value it last received, and the other sends the opposite, so that the bit
changes once per round trip, as in QUIC [RFC9000].

How a node sets it is its own choice, and a receiver MAY ignore it. Nothing in this document is computed
from it.

## 9. Conformance

Every FIPS version 1 implementation has to conform to this document, for links and for end-to-end sessions.
The requirements are in Sections 2, 3 and 7. Sections 4 and 5 describe what a node can do with the reports.
It may do something else.

## 10. Security considerations

The reports are encrypted and authenticated like everything on a link or in a session, so only the peer can
make them. But nobody can check what the peer says. It can:

- report that everything arrives, or that hardly anything does;
- make the round-trip time look shorter, down to 1 ms, or longer, with a false `timestamp_echo` or
  `dwell_time`;
- with both, make its link look cheap, so that others choose it as their parent or next step, or expensive,
  so that they do not;
- report a counter that was never sent. A node that believes it sees a great loss, and takes every honest
  report after that for an old one (Section 4.1);
- claim that an announcement has arrived when it has not, or the reverse, and so prevent it from being sent
  again or have it sent again and again.

Version 1 has no protection against this. The harm is limited: a peer can influence only what others think
of its own link, and it could just as well drop their traffic.

**Common mistakes:**

- Taking a round-trip sample from a `timestamp_echo` of 0.
- Comparing counters from two sessions.
- Setting `cumulative_packets_recv` back to 0 at a rekey.
- Leaving out frames with an unknown message type, or the reports themselves.
- Counting frames of the previous session.

## 11. Privacy considerations

**Someone who listens on a link** cannot read the reports, but can recognize them by their length: a frame
with a `SenderReport` is 84 bytes long, and one with a `ReceiverReport` 104. If a node sends its reports
more often on a fast link, how often they come hints at the round-trip time. The spin bit shows it directly,
if the node sets it that way, to anyone who sees both directions.

**The peer** learns how much of its traffic has arrived and how evenly, and how long the node took to send
the report, which says a little about how busy it is.

**The nodes on the way** of an end-to-end session see only that messages of these lengths pass. They see
neither the reports nor the spin bit in them.

## 12. References

Needed to implement this document:

- FRC-0002, "How to Read an FRC".
- FRC-1201, "FIPS Mesh Protocol Version 1".
- FRC-1501, "FIPS Session Protocol Version 1", for the reports in a session.

For context:

- FRC-1203, "FIPS Multipath Version 1", for links with several paths.
- FRC-1401, "Spanning Tree Protocol Version 1".
- FRC-1402, "Bloom Filter Reachability Version 1".
- FRC-1404, "Mesh Forwarding Version 1".
- [RFC3550] "RTP: A Transport Protocol for Real-Time Applications", RFC 3550, for the jitter.
- [RFC6298] "Computing TCP's Retransmission Timer", RFC 6298.
- [RFC9000] "QUIC: A UDP-Based Multiplexed and Secure Transport", RFC 9000, for the spin bit.

## Appendix A. Test vectors

### A.1 The bytes of the reports

A `SenderReport` with `interval_start_counter` 100, `interval_end_counter` 163, `interval_start_timestamp`
5000, `interval_end_timestamp` 5990, `interval_bytes_sent` 6400, `cumulative_packets_sent` 164 and
`cumulative_bytes_sent` 17000:

- On a link:
  `010000006400000000000000a300000000000000881300006617000000190000a4000000000000006842000000000000`
- In a session:
  `00006400000000000000a300000000000000881300006617000000190000a4000000000000006842000000000000`

A `ReceiverReport` with `highest_counter` 163, `cumulative_packets_recv` 160, `cumulative_bytes_recv` 16000,
`timestamp_echo` 5990, `dwell_time` 12, `max_burst_loss` 2, `mean_burst_loss` 384 (an average of 1.5),
`jitter` 850, `ecn_ce_count` 3, `owd_trend` -20000000, `burst_loss_count` 2, `cumulative_reorder_count` 1,
`interval_packets_recv` 60 and `interval_bytes_recv` 6000:

- On a link:
  `02000000a300000000000000a000000000000000803e000000000000661700000c00020080010000520300000300000000d3cefe02000000010000003c00000070170000`
- In a session:
  `0000a300000000000000a000000000000000803e000000000000661700000c00020080010000520300000300000000d3cefe02000000010000003c00000070170000`

### A.2 Counting

A node that has just begun to measure receives nine frames of 100 bytes in this order. The frames 4, 8 and 9
never arrive, and frame 6 comes after frame 7.

| Counter | Timestamp (ms) | Counted at (ms) | `CE` | `jitter` after it |
| ------: | -------------: | --------------: | :--: | ----------------: |
| 0 | 100 | 5030 | 0 | 0 |
| 1 | 120 | 5052 | 0 | 125 |
| 2 | 140 | 5071 | 0 | 179 |
| 3 | 160 | 5095 | 1 | 418 |
| 5 | 200 | 5130 | 0 | 704 |
| 7 | 240 | 5178 | 0 | 1160 |
| 6 | 220 | 5181 | 0 | 2525 |
| 10 | 300 | 5233 | 0 | 4118 |
| 11 | 320 | 5254 | 0 | 3923 |

There are two runs of missing frames. The first begins at frame 5 with frame 4, grows to 2 at frame 7, and
ends with frame 6. The second begins at frame 10 with frames 8 and 9, and ends at frame 11. A report made at
5266 ms, with an `owd_trend` of 0, has `highest_counter` 11, `cumulative_packets_recv` 9,
`cumulative_bytes_recv` 900, `timestamp_echo` 320, `dwell_time` 12, `max_burst_loss` 2, `mean_burst_loss`
512, `jitter` 3923, `ecn_ce_count` 1, `burst_loss_count` 2, `cumulative_reorder_count` 1,
`interval_packets_recv` 9 and `interval_bytes_recv` 900:

- `020000000b0000000000000009000000000000008403000000000000400100000c00020000020000530f0000010000000000000002000000010000000900000084030000`

The node then changes over to a new session. Frames of 100 bytes with the counters 1, 5, 2 and 3 and the
timestamps 10, 50, 20 and 30 are counted at 6000, 6041, 6043 and 6052 ms. A report made at 6060 ms, with an
`owd_trend` of 0 and without the wait of Section 3.6, goes on with the totals and begins everything else
again:

- `0200000005000000000000000d0000000000000014050000000000001e0000000800030000030000c8070000000000000000000001000000020000000400000090010000`

### A.3 Working out the cost

| Step | What happens | Result |
| ---- | ------------ | ------ |
| 1 | A report with `highest_counter` 99, `cumulative_packets_recv` 100, `timestamp_echo` 1000 and `dwell_time` 5 is processed at 1047 ms | Sample 42 ms, SRTT 42000 us. The first report gives no `forward` yet, which stays 1 |
| 2 | The node itself has received 200 frames, the highest with counter 199 | Nothing to compare with yet. `reverse` stays 1 |
| 3 | A report with 199, 195, 2000 and 10 is processed at 2058 ms | Sample 48 ms, SRTT 42750 us. `forward` 0.95, ETX 1.0526315789473684 |
| 4 | The node has now received 290 frames, the highest with counter 299 | `reverse` 0.9, ETX 1.1695906432748537 |
| 5 | | Cost 1.6695906432748537 |
| 6 | Another report with the values of step 3 arrives | It is not newer, and nothing changes |

### A.4 Has it arrived?

The announcement was sent between the two reports. Each is written as (`highest_counter`,
`cumulative_packets_recv`, `cumulative_reorder_count`).

| Earlier report | Later report | `sent`, `arrived`, `certain` | Result |
| -------------- | ------------ | ---------------------------- | ------ |
| (10, 11, 0), a later session | (20, 21, 0) | 10, 10, 10 | Arrived |
| (10, 11, 0), a later session | (20, 19, 0) | 10, 8, 8 | Lost |
| (10, 11, 0), a later session | (20, 21, 2) | 10, 10, 8 | Cannot tell |
| (10, 11, 0), the first session | (20, 21, 2) | 10, 10, 8 | Arrived |
| (10, 11, 0), a later session | (20, 22, 1) | 10, 11, 10 | Arrived |
| (10, 11, 3), a later session | (20, 21, 2) | `o` is lower | Cannot tell |
| (0, 853, 0), a later session | (8, 861, 0) | No earlier report | Cannot tell |
| None, the first session | (9, 10, 0) | 10, 10, 10 | Arrived |
| None, the first session | (9, 9, 0) | 10, 9, 9 | Lost |
| None, the first session | (9, 10, 1) | 10, 10, 9 | Arrived |

### A.5 Large values

- Two frames: counter 0 with timestamp 0 at 1000 ms, and counter 1 with timestamp 4000000000 at 1010 ms. `D`
  is -1385437424, and `jitter` is 86589839.
- Four frames, all with timestamp 5: counter 0 at 1000 ms, 65537 at 1001 ms, 65538 at 1002 ms and 70000 at
  1003 ms. The first gap is 65536, which is 0 modulo `2^16`, so the first run has the length 0. The length
  of the second is 4461, and a report made at 71003 ms has `burst_loss_count` 2, `max_burst_loss` 4461 and
  `mean_burst_loss` 65535. The last frame was 70,000 ms ago, so `timestamp_echo` is 0 and `dwell_time`
  65535.
