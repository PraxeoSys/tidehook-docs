# TideHook (潮钓)

A platform that matches sea-fishing charter boats with anglers.

This repository is the public plan. It does not contain product source.

## The problem

Charter trips are still booked by phone and word of mouth. Before a deposit goes out, an angler has no clean way to compare boats, packages, or the record of a trip. Boat operators spend their time on ad-hoc coordination instead of a booking book they can actually run.

## What it is

TideHook is a boat-angler matching platform. Boat operators can apply, list vessels and trip packages, and manage bookings. Anglers can browse those listings, request a trip, and follow the order through.

The first client is a WeChat mini program. An independent website is in the plan, so the same inventory can be browsed and booked off the mini program as well.

## How it works

1. A boat operator applies and lists boats and packages.
2. An angler browses listings and places a booking request.
3. The operator confirms or declines, and both sides manage the order in one place.
4. The mini program is the first surface. A public website is the next one.

The platform is being built so that booking rules and identity checks sit on the server, not on whatever the client page claims.

## Status

The product is in closed testing. Listings currently used for testing are not a public catalog, and the platform is not generally open yet.

## Roadmap

- Finish a booking flow that can be used with real operators and anglers, not only test listings.
- Ship the independent website: operator pages, boats, packages, and booking requests.
- Open gradually once the core loop is stable.

## How I use Grok

Grok Bot agents help me write product specs, user-facing rules, and iteration plans, and they help me reason through architecture choices. I review that work before it becomes a decision. The app itself is a product I am building, not an unattended agent output.

## Links

- Me: [zhangzhaoyuan.com](https://zhangzhaoyuan.com)
- Company: [praxeosys.com](https://praxeosys.com)
- Email: [johnny@praxeosys.com](mailto:johnny@praxeosys.com)
