#!/bin/bash
# System Identity Report
echo "===== System Identity Report =====" echo "User: $(whoami)" echo "UID: $(id -u)" echo "Groups: $(groups)" echo "Shell: 
$SHELL" echo "Hostname: $(hostname)" echo "Kernel: $(uname -r)" echo "Uptime: $(uptime -p)"
echo "==========================="