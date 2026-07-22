# Commands & Steps — Burp Suite Basics

## 1) View HTTPS History and Traffic

```
Proxy tab → HTTP History
Click any row → view Request / Response in the split panel
```

## 2) Turn On Intercept

```
Proxy tab → Intercept → click "Intercept is on"
```
After turning Intercept on, requests and responses pause in Burp before
being forwarded — this is what lets you edit them as a man-in-the-middle.

```
Forward   → send the paused request/response through unchanged
Drop      → discard it
```

## 3) Repeater — Manually Resend & Modify Requests

```
Step 1: Turn ON Intercept
Step 2: Capture a request (browse to the target in your browser)
Step 3: Right-click the captured request → Send to Repeater
Step 4: Open the Repeater tab
Step 5: Modify the request body, e.g.:

    username=admin&password=1234

    change to:

    username=admin&password=admin

Step 6: Click "Send"
```
Repeater is used to test how a server reacts to changes — parameter
tampering, auth checks, input validation, etc.

## 4) Filter HTTPS History by Scope

```
Step 1: Open the Target tab
Step 2: Right-click the site → Add to scope
Step 3: Go to Proxy tab → HTTP History
Step 4: Click the filter bar (funnel icon) → enable "Show only in-scope items"
        → Apply & close
```
Now HTTP History shows only requests/responses for the scoped site,
filtering out ads, trackers, and unrelated traffic.

## Quick Reference

| Task | Location |
|---|---|
| View captured traffic | Proxy → HTTP History |
| Intercept live requests | Proxy → Intercept |
| Resend / edit a request | Right-click request → Send to Repeater |
| Limit history to one target | Target → Add to scope → Proxy filter → in-scope only |
