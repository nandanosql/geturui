# GetUrUI: free animated React components

Animated React components, blocks, charts and AI-chat UI built with **Tailwind CSS v4** and **Motion**. Try the components in your browser, then install editable source into your project.

**[Try the free date picker](https://geturui.com/#workbench) · [Follow the Next.js quick start](https://geturui.com/docs/installation)**

[Download the runnable Next.js starter](https://github.com/nandanosql/geturui/releases/tag/date-range-starter-v1.0.0) to see the date picker filter a sample report. The archive includes the component, theme and lockfile.

This repo contains the free, MIT-licensed source. In the live demo, open **Report period**, choose **Last 7 days**, and select **Apply**. You can use the same component in your app without a GetUrUI account.

## Install

1. In a React 19 project with Tailwind CSS v4, run `npx shadcn@latest init` if it does not already have `components.json`. Add the theme tokens once:

   ```bash
   npx shadcn@latest add @geturui/theme
   ```

   Then add `@import "./geturui.css";` at the end of your global stylesheet.

2. Install the free date picker:

   ```bash
   npx shadcn@latest add @geturui/date-picker
   ```

The CLI may ask to replace `components/ui/button.tsx` because the date picker uses the GetUrUI Button. If you already use a customized Button, review the diff before replacing it. The [quick start](https://geturui.com/docs/installation#first) has a runnable `app/page.tsx` example.

You can also copy files straight from this repo. Each one needs `motion`, `lucide-react`, `clsx` and `tailwind-merge`, plus `lib/utils.ts` and `app/geturui.css`.

## MCP server for AI coding agents

[![mcptry](https://mcptry.com/badge/com.geturui/geturui)](https://mcptry.com/servers/com.geturui/geturui) [![GetUrUI MCP connector](https://glama.ai/mcp/connectors/com.geturui/geturui/badges/score.svg)](https://glama.ai/mcp/connectors/com.geturui/geturui)

GetUrUI runs a hosted MCP server, so Claude Code, Cursor, VS Code, Windsurf, Zed and other agents can plan a page, search the catalog and install components for you. Nothing to install: point your client at the URL. Free items work without a token.

**Endpoint:** `https://geturui.com/api/mcp` (streamable HTTP). Listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.geturui/geturui) as `com.geturui/geturui`.

**Claude Code**

```bash
claude mcp add --transport http geturui https://geturui.com/api/mcp
```

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "geturui": { "url": "https://geturui.com/api/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "geturui": { "type": "http", "url": "https://geturui.com/api/mcp" }
  }
}
```

With a GetUrUI Pro token, add the header `Authorization: Bearer gurui_…` to unlock Pro sources.

| Tool | What it does |
| --- | --- |
| `plan_ui` | Turns a brief ("pricing page with a seat calculator") into a section-by-section plan with the component to install for each, and says when nothing fits |
| `search_components` | Plain-words search across components, blocks, AI pieces, charts and illustrations |
| `get_component` | Props, usage, dependencies and source for one item |
| `install_command` | The exact shadcn CLI command for an item |
| `get_design_guide` | Design guides for landing, pricing, dashboard, settings, onboarding, auth, AI chat and store pages |
| `list_recipes` / `get_recipe` | Tested full-page stacks with the page file that wires them |
| `list_templates` | Full-site templates with live previews |
| `list_collections` | What the catalog covers |

You can browse the tools and their quality scores on [Glama](https://glama.ai/mcp/connectors/com.geturui/geturui) or [mcptry](https://mcptry.com/servers/com.geturui/geturui), and test the server there before adding it. More in [For coding agents](https://geturui.com/mcp). There's also an [llms.txt](https://geturui.com/llms.txt).

## What's inside

### Components (47)

| Component | Install |
| --- | --- |
| [Alert](https://geturui.com/docs/alert) | `npx shadcn@latest add https://geturui.com/r/alert.json` |
| [Animated Badge](https://geturui.com/docs/badge) | `npx shadcn@latest add https://geturui.com/r/badge.json` |
| [Animated Context Menu](https://geturui.com/docs/context-menu) | `npx shadcn@latest add https://geturui.com/r/context-menu.json` |
| [Avatar](https://geturui.com/docs/avatar) | `npx shadcn@latest add https://geturui.com/r/avatar.json` |
| [Bottom Sheet](https://geturui.com/docs/bottom-sheet) | `npx shadcn@latest add https://geturui.com/r/bottom-sheet.json` |
| [Bouncy Accordion](https://geturui.com/docs/accordion) | `npx shadcn@latest add https://geturui.com/r/accordion.json` |
| [Breadcrumbs](https://geturui.com/docs/breadcrumbs) | `npx shadcn@latest add https://geturui.com/r/breadcrumbs.json` |
| [Button](https://geturui.com/docs/button) | `npx shadcn@latest add https://geturui.com/r/button.json` |
| [Calendar](https://geturui.com/docs/calendar) | `npx shadcn@latest add https://geturui.com/r/calendar.json` |
| [Card Input](https://geturui.com/docs/card-input) | `npx shadcn@latest add https://geturui.com/r/card-input.json` |
| [Checkbox](https://geturui.com/docs/checkbox) | `npx shadcn@latest add https://geturui.com/r/checkbox.json` |
| [Combobox](https://geturui.com/docs/combobox) | `npx shadcn@latest add https://geturui.com/r/combobox.json` |
| [Command Palette](https://geturui.com/docs/command-palette) | `npx shadcn@latest add https://geturui.com/r/command-palette.json` |
| [Copy Button](https://geturui.com/docs/copy-button) | `npx shadcn@latest add https://geturui.com/r/copy-button.json` |
| [Date picker](https://geturui.com/docs/date-picker) | `npx shadcn@latest add https://geturui.com/r/date-picker.json` |
| [Dialog](https://geturui.com/docs/dialog) | `npx shadcn@latest add https://geturui.com/r/dialog.json` |
| [Dock](https://geturui.com/docs/dock) | `npx shadcn@latest add https://geturui.com/r/dock.json` |
| [Drawer](https://geturui.com/docs/drawer) | `npx shadcn@latest add https://geturui.com/r/drawer.json` |
| [Dropdown Menu](https://geturui.com/docs/dropdown) | `npx shadcn@latest add https://geturui.com/r/dropdown.json` |
| [Field](https://geturui.com/docs/field) | `npx shadcn@latest add https://geturui.com/r/field.json` |
| [File Tree](https://geturui.com/docs/file-tree) | `npx shadcn@latest add https://geturui.com/r/file-tree.json` |
| [Input](https://geturui.com/docs/input) | `npx shadcn@latest add https://geturui.com/r/input.json` |
| [Marquee](https://geturui.com/docs/marquee) | `npx shadcn@latest add https://geturui.com/r/marquee.json` |
| [Morph Label](https://geturui.com/docs/morph-label) | `npx shadcn@latest add https://geturui.com/r/morph-label.json` |
| [Number Input](https://geturui.com/docs/number-input) | `npx shadcn@latest add https://geturui.com/r/number-input.json` |
| [OTP Input](https://geturui.com/docs/otp-input) | `npx shadcn@latest add https://geturui.com/r/otp-input.json` |
| [Odometer Number](https://geturui.com/docs/number-ticker) | `npx shadcn@latest add https://geturui.com/r/number-ticker.json` |
| [Origin Modal](https://geturui.com/docs/morphing-modal) | `npx shadcn@latest add https://geturui.com/r/morphing-modal.json` |
| [Pagination](https://geturui.com/docs/pagination) | `npx shadcn@latest add https://geturui.com/r/pagination.json` |
| [Password Input](https://geturui.com/docs/password-input) | `npx shadcn@latest add https://geturui.com/r/password-input.json` |
| [Popover](https://geturui.com/docs/popover) | `npx shadcn@latest add https://geturui.com/r/popover.json` |
| [Radio group](https://geturui.com/docs/radio-group) | `npx shadcn@latest add https://geturui.com/r/radio-group.json` |
| [Range Slider](https://geturui.com/docs/range-slider) | `npx shadcn@latest add https://geturui.com/r/range-slider.json` |
| [Select](https://geturui.com/docs/select) | `npx shadcn@latest add https://geturui.com/r/select.json` |
| [Spinner](https://geturui.com/docs/spinner) | `npx shadcn@latest add https://geturui.com/r/spinner.json` |
| [Stepper](https://geturui.com/docs/stepper) | `npx shadcn@latest add https://geturui.com/r/stepper.json` |
| [Switch](https://geturui.com/docs/switch) | `npx shadcn@latest add https://geturui.com/r/switch.json` |
| [Tabs](https://geturui.com/docs/tabs) | `npx shadcn@latest add https://geturui.com/r/tabs.json` |
| [Tag group](https://geturui.com/docs/tag-group) | `npx shadcn@latest add https://geturui.com/r/tag-group.json` |
| [Tag input](https://geturui.com/docs/tag-input) | `npx shadcn@latest add https://geturui.com/r/tag-input.json` |
| [Tag select](https://geturui.com/docs/tag-select) | `npx shadcn@latest add https://geturui.com/r/tag-select.json` |
| [Text Animation](https://geturui.com/docs/text-animation) | `npx shadcn@latest add https://geturui.com/r/text-animation.json` |
| [Textarea](https://geturui.com/docs/textarea) | `npx shadcn@latest add https://geturui.com/r/textarea.json` |
| [Theme Toggle](https://geturui.com/docs/theme-toggle) | `npx shadcn@latest add https://geturui.com/r/theme-toggle.json` |
| [Tilt Card](https://geturui.com/docs/tilt-card) | `npx shadcn@latest add https://geturui.com/r/tilt-card.json` |
| [Toasts](https://geturui.com/docs/toast) | `npx shadcn@latest add https://geturui.com/r/toast.json` |
| [Tooltip](https://geturui.com/docs/tooltip) | `npx shadcn@latest add https://geturui.com/r/tooltip.json` |

### Blocks (10)

| Component | Install |
| --- | --- |
| [CTA Banner](https://geturui.com/docs/cta-banner) | `npx shadcn@latest add https://geturui.com/r/cta-banner.json` |
| [FAQ](https://geturui.com/docs/faq-section) | `npx shadcn@latest add https://geturui.com/r/faq-section.json` |
| [Feature Grid](https://geturui.com/docs/feature-grid) | `npx shadcn@latest add https://geturui.com/r/feature-grid.json` |
| [Footer](https://geturui.com/docs/footer-block) | `npx shadcn@latest add https://geturui.com/r/footer-block.json` |
| [Hero](https://geturui.com/docs/hero-section) | `npx shadcn@latest add https://geturui.com/r/hero-section.json` |
| [Logo Cloud](https://geturui.com/docs/logo-cloud) | `npx shadcn@latest add https://geturui.com/r/logo-cloud.json` |
| [Pricing](https://geturui.com/docs/pricing-section) | `npx shadcn@latest add https://geturui.com/r/pricing-section.json` |
| [Sign Up Form](https://geturui.com/docs/sign-up-form) | `npx shadcn@latest add https://geturui.com/r/sign-up-form.json` |
| [Stats](https://geturui.com/docs/stats-section) | `npx shadcn@latest add https://geturui.com/r/stats-section.json` |
| [Testimonials](https://geturui.com/docs/testimonials-wall) | `npx shadcn@latest add https://geturui.com/r/testimonials-wall.json` |

### AI interfaces (5)

| Component | Install |
| --- | --- |
| [Citations](https://geturui.com/docs/citations) | `npx shadcn@latest add https://geturui.com/r/citations.json` |
| [Code Block](https://geturui.com/docs/code-block) | `npx shadcn@latest add https://geturui.com/r/code-block.json` |
| [Message Bubble](https://geturui.com/docs/message-bubble) | `npx shadcn@latest add https://geturui.com/r/message-bubble.json` |
| [Prompt Input](https://geturui.com/docs/prompt-input) | `npx shadcn@latest add https://geturui.com/r/prompt-input.json` |
| [Token Stream](https://geturui.com/docs/streaming-response) | `npx shadcn@latest add https://geturui.com/r/streaming-response.json` |

### Charts (4)

| Component | Install |
| --- | --- |
| [Donut Chart](https://geturui.com/docs/donut-chart) | `npx shadcn@latest add https://geturui.com/r/donut-chart.json` |
| [Funnel Chart](https://geturui.com/docs/funnel-chart) | `npx shadcn@latest add https://geturui.com/r/funnel-chart.json` |
| [Share of Total Chart](https://geturui.com/docs/composition-chart) | `npx shadcn@latest add https://geturui.com/r/composition-chart.json` |
| [Sparkline Stats](https://geturui.com/docs/sparkline-stats) | `npx shadcn@latest add https://geturui.com/r/sparkline-stats.json` |

### Examples (11)

| Component | Install |
| --- | --- |
| [Blog cards](https://geturui.com/docs/blog-cards) | `npx shadcn@latest add https://geturui.com/r/blog-cards.json` |
| [Chat bubbles](https://geturui.com/docs/chat-bubbles) | `npx shadcn@latest add https://geturui.com/r/chat-bubbles.json` |
| [Integration cards](https://geturui.com/docs/integration-cards) | `npx shadcn@latest add https://geturui.com/r/integration-cards.json` |
| [Line charts](https://geturui.com/docs/line-charts) | `npx shadcn@latest add https://geturui.com/r/line-charts.json` |
| [Review cards](https://geturui.com/docs/review-cards) | `npx shadcn@latest add https://geturui.com/r/review-cards.json` |
| [Social posts](https://geturui.com/docs/social-posts) | `npx shadcn@latest add https://geturui.com/r/social-posts.json` |
| [Stat cards](https://geturui.com/docs/stat-cards) | `npx shadcn@latest add https://geturui.com/r/stat-cards.json` |
| [Switch cards](https://geturui.com/docs/switch-cards) | `npx shadcn@latest add https://geturui.com/r/switch-cards.json` |
| [Theme switchers](https://geturui.com/docs/theme-switchers) | `npx shadcn@latest add https://geturui.com/r/theme-switchers.json` |
| [User menus](https://geturui.com/docs/user-menus) | `npx shadcn@latest add https://geturui.com/r/user-menus.json` |
| [Welcome cards](https://geturui.com/docs/welcome-cards) | `npx shadcn@latest add https://geturui.com/r/welcome-cards.json` |

## Want more?

[GetUrUI Pro](https://geturui.com/pricing) adds 226 more designs, 31 full templates (SaaS, dashboards, commerce, docs, wellness) and Background Studio, for a one-time $149.

## License

MIT. See [LICENSE](LICENSE). Built by a solo maker, [@nandanpri](https://x.com/nandanpri) on X.
