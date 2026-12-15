import subprocess
import ipaddress
import os

print("=" * 50)
print("       NETWORK PORT SCANNER")
print("       Cybersecurity Project")
print("=" * 50)

target = input("Enter your private network IP/CIDR: ")

try:
    network = ipaddress.ip_network(target, strict=False)

    if not network.is_private:
        print("Please enter a private network address.")
        exit()

    print("\nStarting network scan...")
    
    result = subprocess.run(
        ["nmap", "-sV", "--top-ports", "100",
         "-oN", "scan_results.txt", str(network)],
        capture_output=True,
        text=True
    )

    if result.returncode == 0:
        print("\nScan completed successfully!")
        print("\nScan Results:")
        print(result.stdout)
        print("\nResults saved in scan_results.txt")

    else:
        print("Nmap error:")
        print(result.stderr)

except ValueError:
    print("Invalid IP address or network range.")

except FileNotFoundError:
    print("Nmap is not installed or not found.")
    print("Please install Nmap first.")
