# Exotel Voice WebSDK — Sample Applications

> ## This repository has moved
>
> The Exotel Voice WebSDK, its sample applications and the integration guides now live in a
> single repository:
>
> ### **https://github.com/exotel/webrtc-client-sdk**
>
> Releases are published there. This repository is no longer updated.

## Where things went

| What you were looking for | Where it is now |
| --- | --- |
| npm sample app + npm integration guide | [`demo-npm/`](https://github.com/exotel/webrtc-client-sdk/tree/master/demo-npm) |
| Bundle (non-npm) sample app + bundle integration guide | [`demo-non-npm/`](https://github.com/exotel/webrtc-client-sdk/tree/master/demo-non-npm) |
| SDK source | [`webrtc-client-sdk/`](https://github.com/exotel/webrtc-client-sdk/tree/master/webrtc-client-sdk) and [`webrtc-core-sdk/`](https://github.com/exotel/webrtc-client-sdk/tree/master/webrtc-core-sdk) |
| Changelog | [`Changelog.md`](https://github.com/exotel/webrtc-client-sdk/blob/master/Changelog.md) |
| Releases / SDK tarball | [releases](https://github.com/exotel/webrtc-client-sdk/releases) |

## Product documentation

| Guide | Link |
| --- | --- |
| Client WebSDK | https://docs.exotel.com/voice-apis/client-websdk |
| Subscriber Management API | https://docs.exotel.com/voice-apis/-qbf-subscriber-management-api |

## Support

Write to hello@exotel.in for any support required with integration.

### Web performance metrics

The demo-npm demo uses web-vitals 6, including INP in place of FID.
After installing dependencies from the company Nexus registry, run
`cd demo-npm && CI=true npm test -- --watchAll=false --runInBand reportWebVitals.test.js`
to verify metric callback registration, and `npm run build` to build the demo.
