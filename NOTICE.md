# Notices

Independent local Wi-Fi diagnostic prototype. No DR2Viewer source is included.
No Volvo or Microsoft binaries are included. The native Wi-Fi calls are read-only;
WlanConnect / WlanDisconnect / profile creation or deletion are not called.

Build helpers, minimal Qt declarations, argument handling and OpenIHU runtime
are copied from aaayd/SPAppstore tree bdb8cb1329524401183148f6fc4b11e5830e1ebf
(GitHub main, retrieved 2026-12-29).
SPAppstore material is subject to PolyForm Noncommercial 1.0.0; see vendor/spappstore/LICENSE.md.
The embedded OpenIHU runtime is MIT; see vendor/spappstore/ihu/openihu/LICENSE.
Keep these notices and licence texts with redistributed packages.

The Qt import list is extended during the build for QVariant(QString).
Other vendor files are retained unchanged. This prototype is for noncommercial use.

QR encoding: Project Nayuki, QR-Code-generator C implementation (MIT).
The upstream copyright and licence are preserved in vendor/qrcodegen/qrcodegen.h
and included in the car package as licenses/QR-Code-generator.txt.
PC photo decoding: cozmo/jsQR, Apache-2.0; licence in tools/vendor/jsQR-LICENSE.txt.
Neither component uploads diagnostics or accesses the network.

tools/repo-tool.py is copied unchanged from aaayd/SPAppstore-SampleRepo,
blob 353cf66619af967da69a0754408b07bbe6755f57 (2026-12-29), also under
PolyForm Noncommercial 1.0.0; its required copyright notice is preserved.
