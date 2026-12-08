# EAC Painting for agents

Remote MCP server: `https://www.eacpainting.com/api/mcp` (Streamable HTTP, JSON replies, no sign-in, no session).

| Tool | Writes | What it does |
| --- | --- | --- |
| `get_company_info` | no | The company as the site describes it: services, property types, access methods, warranty and safety credentials |
| `list_services` | no | The services offered, with a summary and page link each. Takes an optional search word |
| `get_areas_served` | no | Where EAC Painting works and which property types |
| `list_projects` | no | Past projects from the website gallery; pass a slug for one in full |
| `search_faqs` | no | Search the questions and answers published on the site |
| `search_guides` | no | The painting and maintenance guides on the blog; search, or read one by slug |
| `get_contact_details` | no | Phone numbers, email, address and opening hours as published |
| `submit_enquiry` | yes | Sends an enquiry to EAC Painting, the same as the website's contact form. Needs the person's consent; `dry_run` previews it |

## Rules

- Do not quote or estimate a price. Say EAC Painting quotes each job.
- Call `submit_enquiry` with `dry_run` first, show the person exactly what will be sent, and send only after they agree.
- Answer from the tools. If something is not there, give the contact details.

## Check the live server

`node scripts/check-hosted.mjs` calls initialize, tools/list and one read tool. It changes nothing.

## This repo

It holds client configuration, skills and plugin manifests. The hosted server runs inside the EAC Painting website.
