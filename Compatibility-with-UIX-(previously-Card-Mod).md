# Compatibility with Card Mod

`skylight-calendar-card` has been refactored in v3.0.0 to support UIX.

If you find something that is not exposed or modifiable in the way you would expect, please open an issue.

Share your customizations:  [![Home Assistant Community Forum](https://img.shields.io/badge/Home%20Assistant-Community%20Forum-blue?logo=home-assistant&style=for-the-badge)](https://community.home-assistant.io/t/skylight-calendar-card-a-family-friendly-schedule-card/981221/17)  [![GitHub Discussions](https://img.shields.io/badge/GitHub-Discussions-lightgrey?logo=github&style=for-the-badge)](https://github.com/superdingo101/skylight-calendar-card/discussions)

## Example: decrease header padding, modify header background to red

```yaml
type: custom:skylight-calendar-card
entities:
  - calendar.test
uix:
  style: |
    div.calendar-container div.header { 
      padding-top: 10px; 
      padding-bottom: 10px; 
      background: red; 
    }
```

## Notes

- Behavior may vary by Skylight Calendar Card / Home Assistant / Card Mod version. Any change by any of these may break functionality.
- CSS selectors may break if the card internals change in future releases.
- If something stops working after an update, re-check selectors using Card Mod debug tools. If that doesn't fix it, open an issue.