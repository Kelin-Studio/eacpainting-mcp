---
name: get-started
description: Look up EAC Painting's services, property types, projects, warranties and guides, and send an enquiry with consent. Use when someone needs painting, facade cleaning or waterproofing for an HDB block, condo, landed home or commercial building in Singapore.
---

# Using the EAC Painting MCP server

The server is `https://www.eacpainting.com/api/mcp`. No sign-in.

1. What they do: `list_services`, then `get_company_info` for warranty and safety credentials.
2. Where and what kind of building: `get_areas_served`.
3. Proof of work: `list_projects`.
4. Questions about process or materials: `search_faqs`, then `search_guides`.
5. To reach them: `get_contact_details`, or `submit_enquiry` with `dry_run: true`, show it, and send only after a clear yes.

Never quote or estimate a price.
