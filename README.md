# Лабораторна робота №4 — NAT (iptables)

Дисципліна «Тестування та контроль якості (QA) вбудованих систем»
Овсяник Оксана, група ІС-33

Роботу виконано 1 грудня 2026 на власному комп'ютері: Ubuntu 26.04.1 LTS у WSL2, користувач `oksana`, хост `DESKTOP-523JC61`.

- PC1 — сама Ubuntu: DHCP-сервер, NAT (iptables MASQUERADE), вихід в Інтернет через `eth0`.
- PC2 — network namespace `pc2`, з'єднаний з PC1 через veth-пару, адреса 10.0.0.10/24 від DHCP.

## Файли
| Файл | Вміст |
| --- | --- |
| `lab4_terminal.log` | Повний запис сеансу терміналу (команда `script`) з користувачем і часом кожної команди |
| `history_lab4.txt` | Історія команд ЛР4 |
| `dhcpd.conf` | Конфігурація DHCP-сервера |
| `iptables.rules` | Збережені правила NAT (`iptables-save`) |
| `nat_inside.pcapng` | Захоплення ping з PC2 на veth-pc1 (джерело 10.0.0.10) |
| `nat_outside.pcapng` | Захоплення того ж трафіку на eth0 після NAT (джерело — адреса PC1) |

## Тестова документація (у звіті)
- DHCP/NAT Test Plan
- Test Cases: TC-DHCP-01…04, TC-NAT-01…04 — Passed
- Defect Reports: BUG-01 ip_forward вимкнено, BUG-02 немає MASQUERADE, BUG-03 неіснуючий інтерфейс wlp2s0, BUG-04 неправильний DNS у dhcpd.conf, BUG-05 dhcpd не стартує при швидкому перезапуску
