
- find /tmp /var/tmp /dev/shm -type f — Audit world-writable directories where attackers commonly hide
- payloads.find / -name ".*" -type f 2>/dev/null — Locate hidden files across the entire file system (files starting with a dot)
- .find / -type f -perm -4000 2>/dev/null — Find all SUID files. Attackers often alter these permissions to maintain root privileges.