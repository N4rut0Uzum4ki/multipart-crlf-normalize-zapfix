# multipart-crlf-normalize-zapfix
Fixes CRLF-stripping bug when overtyping multipart headers/body in ZAP's Request Editor (zaproxy/zaproxy#7976)

A small ZAP add-on that fixes an annoying bug when editing multipart requests in the Request Editor.

## The bug

Original issue: [zaproxy/zaproxy#7976](https://github.com/zaproxy/zaproxy/issues/7976). Confirmed still reproducible on ZAP 2.17.1: open a multipart upload request in the Request Editor, highlight the `Content-Type` value (or any other header/metadata field for the uploaded file) and overtype it — ZAP silently drops the CR on that line.

The Text view still looks completely normal, but the server comes back with a "missing parameter" error. You only see it if you switch to Hex view — the line is missing the `0d` byte (CR), only `0a` (LF) is left.

Ran into this while doing the PortSwigger "Web shell upload via Content-Type restriction bypass" lab — kept editing the Content-Type to bypass the filter and kept getting the error, until I figured out ZAP was the one eating the CR, not me.

Specifically: uploading a file, then deleting the image content and pasting in a PHP web shell payload instead, while keeping the filename/extension trick to bypass the Content-Type check — that's the step where editing Content-Type back and forth kept triggering the CR-stripping bug.

## What this add-on does

Hooks into every outgoing multipart request right before it's sent, scans each header line for every attached part, and re-inserts the CR wherever it's missing. Then it updates `Content-Length` to match. It works at the output stage rather than patching ZAP's core Request Editor code.

## Before you use it

- It normalizes CRLF on **every** outgoing multipart request, not just the ones you edit by hand. If you're intentionally testing malformed CRLF (CRLF injection, request smuggling), it'll silently "fix" your request before it's sent — which can skew results without you noticing. Disable it, or only load it when you're actively working around this specific bug.
- It also runs during Active Scan and Fuzzer, where traffic volume is much higher, so expect a small overhead on large scans.

## How to install

1. Download the `.zap` file from [Releases](../../releases)
2. In ZAP: `File` → `Load Add-on File…` → pick the file
3. That's it, no restart needed

Tested on ZAP 2.17.1.

## Note

Alpha build, written as a personal workaround — not an official ZAP team add-on. Use it if you're hitting the same bug, don't expect it to cover every edge case. Found a problem? Open an issue in this repo.
