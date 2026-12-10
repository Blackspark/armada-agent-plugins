# Armada t1 — MCP tool directory: feature `t1-unfiled`

Build: 1.14.0-1025-f23da61
Tools: 1
Feature: t1-unfiled

These tools exist only for a firm granted the `t1-unfiled` feature at Armada ID. A tool listed here that is not on your tools/list is not yours in this session: the firm has not enabled the feature, and nothing in this file applies. `whoami` says which features the firm holds and which directory files to read.

## unfiled_document_list — List unfiled documents

*read-only*

Lists documents that reached the firm with no tax file to receive them (SR-279): a connector or agent delivered them for a client and tax year that has no file, under the firm's default 'notice' policy, or for no client it could match (client_id null). Each row: label, kind, filename, content type and size, client, tax_year, route (connector, agent, user, sync), origin_note (sender, subject, folder), received_at, and for closed rows who filed or discarded it and why. A waiting document for a known client files itself the moment that year's file is created (taxfile_create); otherwise tell the preparer it is waiting — filing into a particular file or discarding is a person's decision on the Unfiled documents page, never the agent's.

## Parameters

- **`status`** (string; optional; one of `waiting`, `filed`, `discarded`, `all`)
  waiting (default), filed, discarded or all.
- **`client_id`** (string; optional)
  Only this client's documents.
