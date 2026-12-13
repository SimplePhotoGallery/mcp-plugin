# Simple Photo Gallery remote MCP plugin

This repository contains the listing and installation files for the hosted MCP server.

Simple Photo Gallery is a hosted tool for turning a collection of photos and videos into a shareable gallery. Organize sections, captions, and covers in the editor or from a compatible AI assistant. Review the draft and publish with public, unlisted, or private visibility. The hosted MCP uses OAuth and scopes access to the user's account.

## Connect

Add `https://app.simple.photo/api/mcp` as a remote Streamable HTTP server. Complete OAuth in a compatible client to use account tools.

Try this prompt after connecting.

> Open my trip gallery, suggest sections by place and a cover photo, and show the proposed edits.

[Setup](https://simple.photo/connect-ai/) · [Privacy](https://simple.photo/privacy/) · [Product website](https://simple.photo/)

[Organize photos with AI](https://simple.photo/ai-photo-organizer/) · [Private sharing](https://simple.photo/private-photo-sharing/) · [Gallery examples](https://simple.photo/examples/)

## Claude workflows

Use setup to check the connection, create-gallery for a private draft, organize-gallery for curation, and publish-gallery for a final audience check. The simple-photo-gallery skill guides general gallery management. Requires a Simple Photo account. Storage and optional analysis depend on the account plan. The remote service receives the selected content and tool inputs. Review the [privacy policy](https://simple.photo/privacy/) or contact [support](mailto:hey@simple.photo).

## Connect with Kiro

[Add Simple Photo Gallery to Kiro](https://kiro.dev/launch/mcp/add?name=simple-photo-gallery&config=%7B%22url%22%3A%22https%3A%2F%2Fapp.simple.photo%2Fapi%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D), then sign in to authorize access.

For support, email [hey@simple.photo](mailto:hey@simple.photo).

## Gemini CLI

```sh
gemini extensions install https://github.com/SimplePhotoGallery/mcp-plugin
```

In Gemini CLI, run `/mcp auth simple-photo-gallery` to sign in to your Simple Photo Gallery account.
