# Beam panel on macOS

The user accepted both Beam panels and confirmed clean exits on December 18, 2026. Both Desktop shortcuts separately launched the expected installation and exited with status 0. The screenshots below come from a separate native window check with the same installed LCProp (d3d4f29) and LaunchPlane (fa5b645), using default beams.

| Application | Window | Beam panel | Parameter scroll range (horizontal, vertical) |
|---|---|---|---|
| LC | 1200 × 760 | 1176 × 598 | 0, 0 |
| PR | 1450 × 900 | 1426 × 698 | 0, 0 |
| PR resized | 1200 × 760 | 1176 × 558 | 0, 0 |

Open Beam and check that every editor through Laser and the read-only kx, ky values fits. Shrink PR to the smaller size, then restore it. The checks found every control within the visible area and the default status text fully visible throughout. Longer lists scroll independently. Smaller windows or longer messages may still require scrolling.

The automated layout test in tests/test_preview_layout.py selects the last of 12 beams at each panel size and verifies that the settings remain unchanged. No simulation is needed.

## LC
![LC Beam panel at default size](beamLC.png)

## PR
![PR Beam panel at default size](beamPR.png)
