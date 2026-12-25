# EmbedPhama

**Integrated pharmacy software — a painless backpack for the pharmacy.**

[English](README.md) · [فارسی](README.fa.md)

![Status](https://img.shields.io/badge/status-in%20build-0969da?style=flat-square) ![Core](https://img.shields.io/badge/core-private-57606a?style=flat-square) ![Evidence](https://img.shields.io/badge/evidence-dated%202026--12--25-1a7f37?style=flat-square)



> This is a public showcase. The product core is private; no operational
> code, keys or pharmacy data are published here. Status figures below are
> read from the private repository and dated, so the work can be judged on
> evidence rather than claims.

## The problem

Incumbent pharmacy software holds ten years of hard cases — three insurer
routes, quota medicines, returns before and after cashier settlement,
distributor debt, insurance claims and deductions — but puts each case on the
user as a separate form, path and delete button. The promised automation
arrives only with a permanent specialist operator. Day one has no guided
start, similar drug names are one click apart, and a burned quota barcode can
leave a sensitive medicine unsellable on the pharmacy's hands.

## Who it serves

Pharmacy teams where roles merge in practice: at the end of a shift one person
does free sale, prescription work and cashier. The first user is our own
pharmacy; our own problems are solved first, in the open queue, before any
other pharmacy is asked to trust it.


## Six workspaces, one core

Free sale, prescription, cashier, warehouse, owner and support each get their
own surface. Switching is one tap, there is no role lock, and suspended work
stays resumable per workspace. The product is not chat-centred: a narrow
internal command bar translates a Persian command, in any wording, into a
predefined task; on ambiguity it returns options instead of guessing.

## Design principles

- Automation takes work off the human; no technical-efficiency tax.
- Mistakes are impossible or harmless: no delete, only cancel with a reason
  and an always-available way back.
- Every number carries unit, source and date. Rial on screen and Toman in
  the head is a designed-out error class.
- Patient promise, company debt, insurer claim and deduction reason each
  have their own name and page.
- Guided start and migration; no empty guess-screen on day one.
- Acceptance yardstick: a new technician without dedicated training finishes
  correctly in a queue; an elderly patient uses the patient surface without
  confusion.

## Architecture, at showcase level

TypeScript end to end, web-first and offline-first. A modular monolith core,
a thin serverless edge and an always-on Android box inside the pharmacy. One
codebase serves Android and the box, Linux and Windows through the browser or
a light desktop shell, and iPhone as an installable web app. Tenant data is
separate per tenant, stored offline-first with a sync queue, so a network cut
never stops the work. Pharmacy operational data never enters any pooling
layer; full export is a user right from day one, and there is no vendor
control channel.

## Honest status — 2026-12-25

| Evidence | Figure |
| --- | --- |
| Automated tests green in the quality gate | **149** |
| Merged pull requests in the private core | **13** |
| Architecture decision records | **14** |
| Independent review rounds with regression tests per finding | **2** |
| Role workspaces on one core | **6** |
| Field proof in a real pharmacy | **Open — not yet claimed** |

Core slices for all seven build stages exist on main: document core and
reversal; free sale and cashier; warehouse intake; prescription and
insurance with the quota barcode as the last step; owner and accounting;
guided start and migration; first-wave deployment capped at ten tenants.
Persona tests cover the new technician, the end-of-shift all-rounder, the
warehouse keeper, the prescription writer and the owner, on synthetic data
only.

What is **not** done yet, stated plainly: proof with real users in our own
pharmacy, real invoice-entry timing, an on-device agent benchmark on real
hardware, and deployment on the pharmacy box. Stage issues stay open until
those gates pass.

## Why a private core with a public showcase

The pharmacy is the buyer and its data is a trust. Publishing the core would
publish the map of a live operation. This page therefore shows the problem,
the design and the dated evidence — enough for an employer or partner to
judge the work, nothing an imitator can lift.
