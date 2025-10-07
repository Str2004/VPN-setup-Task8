# VPN Setup Using ProtonVPN

## Objective
To configure and verify a VPN connection using ProtonVPN Free Tier and understand how VPNs enhance privacy and security by encrypting internet traffic.

## Tools Used
- ProtonVPN (Free Tier)
- whatismyipaddress.com (for IP verification)
- Windows 10 operating system (may vary os to os)

## Steps Performed
1. Created a free account at [https://protonvpn.com](https://protonvpn.com).
2. Downloaded and installed the ProtonVPN desktop application.
3. Logged into the app using registered credentials.
4. Used **Quick Connect** to connect to the nearest VPN server.
5. Verified IP change using [https://whatismyipaddress.com](https://whatismyipaddress.com):
   - **Before VPN:** Displayed local IP (India)
   - **After VPN:** Displayed foreign IP (e.g., Germany/Netherlands)
6. Browsed websites securely to confirm the VPN encryption was active.
7. Disconnected from the VPN and compared connection speed and IP.

## Observations
- IP address changed after connection, confirming VPN functionality.
- Internet speed slightly decreased due to encryption overhead.
- Network traffic was encrypted, ensuring privacy and protection from tracking.
- All websites loaded normally, proving stable VPN operation.

## Benefits of Using VPN
- Masks real IP and geographic location.
- Encrypts data on both public and private networks.
- Protects users from eavesdropping on unsecured Wi-Fi.
- Enables secure access to geo-restricted content.

## Limitations
- May cause slight latency or reduced speed.
- Free servers have limited bandwidth and fewer location options.
- Does not ensure full anonymity if logs are retained by the provider.

## Conclusion
ProtonVPN successfully encrypted network traffic and masked the real IP address, ensuring private and secure browsing. VPNs are valuable tools for protecting data on public networks and maintaining online privacy.

## Repository Contents
```
📁 VPN_Setup/
 ┣ 📸 screenshots/
 ┃ ┣ ip_before.png
 ┃ ┗ ip_after.png
 ┣ 🧾 README.md
 ┗ 📄 VPN_Setup_Report.pdf
```
