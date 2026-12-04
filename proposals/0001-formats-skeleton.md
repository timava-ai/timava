# Proposal 0001: formats skeleton

- Author: the founding stewards
- Status: draft (the stewards set this)
- Discussion: (link, added by the stewards)

## The problem

The formats a proof is written in are to be specified in public, one proposal at a time. Today there is nowhere to put them, and no shared list of the parts they will need, so proposals on different parts have no common frame to fit into.

## The idea

Add a skeleton of the formats in `docs/formats/`: headings only, each followed by its open questions and a pointer to the matching question in OPEN-QUESTIONS. It decides nothing. It names the parts so that each can be argued and filled in by its own proposal.

The headings proposed are: purpose, what a receipt states, naming a model, naming a machine, writing a time, versions, encoding, what stays out, and checking.

## What it changes

- Adds `docs/formats/README.md`, which says how the formats are specified and that nothing is decided yet.
- Adds `docs/formats/skeleton.md`, the headings and their open questions.
- Nothing else. No format is defined, and no behaviour changes.

## Open questions

- Do these headings cover the formats? Is a part missing, or should two be one?
- Should the formats stay one document, or become one document per part as proposals fill them in?
- In what order should the parts be filled in?
- How should a later proposal mark a heading as decided?

## Decision

Written by the stewards: accepted, revise, or declined, and why.
