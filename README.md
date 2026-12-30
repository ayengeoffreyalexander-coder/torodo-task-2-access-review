# Task 2: Quarterly User Access Review

Company: Ghatpath Coach Lines Pvt Ltd (fictional training data)
Review date: 30 November 2026
Prepared by: Ayen Geoffrey Alexander

A leaver's access is allowed until 23:59:59 IST on their last working day. A contractor's access ends the same way on the `access_end` date. The table lists every account I found still switched on after that, across the staff directory, Booking Console, Finance System and VPN. A locked Booking Console account counts as switched on because it can be unlocked. All times below are IST.

## Accounts to fix

| Person | System and account | Problem | What to do |
| --- | --- | --- | --- |
| Aarti Deshpande (GCL-0181) | VPN, `aarti.deshpande` | Left 14 Nov 2026. Still on. VPN sessions started 15 Nov at 00:35 and 21 Nov at 22:10. | Escalate to the security lead today. Disable all her accounts and keep the logs. Do not contact her. |
| Aarti Deshpande (GCL-0181) | Directory, `aarti.deshpande` | Left 14 Nov 2026. Still on. Signed in on 21 Nov at 22:11. | Same escalation. Disable today and keep the logs. |
| Ashwini Ghorpade (GCL-0138) | Booking Console, `ashwini.ghorpade@ghatpath.example` | Left 31 Oct 2026. Still on. Signed in on 2 Nov at 10:12. | Escalate to the security lead today. Disable all her accounts and keep the logs. Do not contact her. |
| Madhuri Gavade (GCL-0037) | VPN, `madhuri.gavade` | Left 30 Sep 2026. Still on, in the admin group. | Disable within 1 working day. |
| Harshad Shaikh (GCL-0182) | Finance, `GCL0182` | Left 16 Oct 2026. Still on, with the payment creator role. | Disable within 1 working day. |
| Harshad Shaikh (GCL-0182) | VPN, `harshad.shaikh` | Left 16 Oct 2026. Still on. | Disable within 1 working day. |
| Harshad Shaikh (GCL-0182) | Directory, `harshad.shaikh` | Left 16 Oct 2026. Still on. | Disable within 1 working day. |
| Nikhil Ghorpade (GCL-0028) | Booking Console, `nikhil.ghorpade@ghatpath.example` | Left 14 Aug 2026. Still on, with the counter supervisor role. | Disable within 1 working day. |
| Pallavi Hiremath (GCL-0049) | Booking Console, `pallavi.hiremath@ghatpath.example` | Left 30 Oct 2026. Account is locked but not disabled, and can start refunds. | Disable within 1 working day. |
| Seema Pujari (CTR-04, contractor) | Directory, `ext.seema.pujari` | Contract ended 31 Oct 2026. Still on. | Disable within 1 working day and tell the sponsor, Rajesh Mane. |
| Seema Pujari (CTR-04, contractor) | Booking Console, `ext.seema.pujari@ghatpath.example` | Contract ended 31 Oct 2026. Still on. | Disable within 1 working day and tell the sponsor, Rajesh Mane. |
| Kailas Sawant (CTR-12, contractor) | VPN, `ext.kailas.sawant` | Contract ended 15 Nov 2026. Still on. | Disable within 1 working day and tell the sponsor, Vishal Gaonkar. |

## Message to the IT team

Hi team,

I've finished the quarterly access check, and one item can't wait: Aarti Deshpande's accounts. Her last working day was 14 November, but her VPN account was used on 15 and 21 November, and her directory account signed in on the 21st. Both sessions after she left came from 192.0.2.201, while the earlier ones in our log came from 198.51.100.23. The logs don't tell us who was connected or why, so please treat it as a possible incident. Disable all her accounts today, keep the logs, tell the security lead, and don't contact her.

Ashwini Ghorpade's Booking Console account needs the same handling today. Someone signed in to it on 2 November, two days after she left.

After those two, please start with Madhuri Gavade's admin VPN access and Harshad Shaikh's finance account, which can create payments. The rest of the table should be disabled within one working day.

I also saw three switched-on accounts that I couldn't match to anyone: `r.kulkarni` (VPN), `test.booking` (directory) and `training01@ghatpath.example` (Booking Console). They aren't in the table because I can't show that their owners left. Could someone find the owners, or disable them?

Thank you,
Ayen
