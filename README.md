# Google Cloud VPC Firewall Rules - Egress Deny Rule

## Step-01: Introduction
In this guide, we will learn:
- Create a **Firewall Egress Rule** that **denies** outbound traffic
- Understand the difference between ingress (incoming) and egress (outgoing) rules
- Test connectivity before and after applying egress deny rules
- Use nslookup to identify destination IP addresses

**Why are we doing this?**  
Egress (outbound) firewall rules control traffic leaving your VMs. Egress deny rules are crucial for:
- **Data exfiltration prevention**: Block unauthorized data transfers to external destinations
- **Compliance requirements**: Many regulations require controlling outbound connections
- **Security hardening**: Prevent compromised VMs from communicating with malicious sites
- **Cost control**: Prevent accidental connections to expensive external services
- **Least privilege**: VMs should only connect to explicitly approved destinations

By default, GCP allows all egress traffic. Creating deny rules implements a more secure, restrictive approach.

---

## Step-02: Create VM Instance and Test Default Egress Behavior

**What we do:**
```bash
# Set Project 
gcloud config set project ania-levelup

# Create VM in mysubnet1 (no startup script needed for this demo)
cd 06-VPC-Firewall-Rules-Egress
gcloud compute instances create myvm5-egress \
    --zone=us-central1-a \
    --machine-type=e2-micro \
    --network-interface=subnet=mysubnet1 

# List Compute Instances (Optional)
gcloud compute instances list   

# Connect to myvm5-egress from Cloud Shell using gcloud
gcloud compute ssh --zone "us-central1-a" "myvm5-egress" --project "ania-levelup"
```

**Once connected to the VM, install required tools:**
```bash
# Install dnsutils package (provides nslookup command)
sudo apt update
sudo apt install -y dnsutils

# Install telnet package
sudo apt install -y telnet

# Verify installations
which nslookup
which telnet
which ping
```

**Perform DNS lookup to identify target IP addresses:**
```bash
# Run nslookup command to get IP addresses for google.com
nslookup google.com

# Example output:
# Server:         169.254.169.254
# Address:        169.254.169.254#53
# 
# Non-authoritative answer:
# Name:   google.com
# Address: 142.250.185.46
# Name:   google.com
# Address: 142.250.185.78

# Run nslookup for wikipedia.org
nslookup wikipedia.org

# Example output:
# Server:         169.254.169.254
# Address:        169.254.169.254#53
# 
# Non-authoritative answer:
# Name:   wikipedia.org
# Address: 208.80.154.224
# Name:   wikipedia.org
# Address: 208.80.154.232
```

**Important:** Make a note of the IP addresses from the nslookup output. You'll need these for creating the egress firewall rule in the next step.

**Test connectivity BEFORE applying egress firewall rule:**
```bash
# Test HTTP (port 80) - should succeed
telnet google.com 80
telnet wikipedia.org 80

# Test HTTPS (port 443) - should succeed
telnet google.com 443
telnet wikipedia.org 443

# Test ICMP (ping) - should succeed
ping -c 4 google.com
ping -c 4 wikipedia.org

# Alternative: Test using specific IP addresses from nslookup output
telnet 142.250.185.46 80
telnet 142.250.185.46 443
ping -c 4 142.250.185.46

telnet 208.80.154.224 80
telnet 208.80.154.224 443
ping -c 4 208.80.154.224
```

**Expected Observation:**
- ✅ All telnet tests to ports 80 and 443 should **SUCCEED**
- ✅ ICMP (ping) tests should **SUCCEED**
- This demonstrates the default GCP behavior: all egress traffic is allowed

**Why are we doing this?**  
This step establishes a baseline by testing connectivity before applying any egress rules:
- **nslookup**: Identifies the exact IP addresses we want to block (websites can have multiple IPs)
- **telnet**: Tests TCP connectivity to specific ports (HTTP 80, HTTPS 443)
- **ping**: Tests ICMP connectivity (different protocol than TCP)
- **Baseline testing**: Proves connectivity works before we deny it

Understanding the IP address ranges (e.g., 142.250.185.0/24 for Google, 208.80.154.0/24 for Wikipedia) allows us to create precise firewall rules.

---

## Step-03: Create Egress Deny Firewall Rule

**What we do:**

**First, determine the correct IP ranges from nslookup output:**
```bash
# From the nslookup results, identify the IP ranges
# Example for Google: 142.250.185.46 falls in 142.250.185.0/24
# Example for Wikipedia: 208.80.154.224 falls in 208.80.154.0/24
# We'll use /24 to cover the entire subnet for each
```

**Option 1: Using Web Console**
- Go to VPC Networks → vpc2-custom → FIREWALLS → ADD FIREWALL RULE
- **Name:** fw-egress-deny-80-443-icmp
- **Description:** Deny outbound to google.com and wikipedia.org on port 80, 443 and ICMP
- **Network:** vpc2-custom
- **Priority:** 1000
- **Direction of traffic:** Egress
- **Action on match:** Deny
- **Targets:** All Instances in the network
- **Destination filter:** IPv4 ranges
- **Destination IPv4 range:** 142.250.185.0/24,208.80.154.0/24 (based on your nslookup output)
- **Source filter:** None
- **Protocols and ports:** Specified protocols and ports
- **TCP:** 80,443
- **Other protocols:** icmp
- Click on **CREATE**

**Option 2: Using CLI**
```bash
# Create egress deny firewall rule for google.com and wikipedia.org
gcloud compute firewall-rules create fw-egress-deny-80-443-icmp \
    --project=ania-levelupm \
    --description="Deny outbound to google.com and wikipedia.org on port 80, 443 and ICMP" \
    --direction=EGRESS \
    --priority=1000 \
    --network=vpc2-custom \
    --action=DENY \
    --rules=tcp:80,tcp:443,icmp \
    --destination-ranges=142.250.185.0/24,208.80.154.0/24

# Verify firewall rule creation
gcloud compute firewall-rules list --filter="network:vpc2-custom"
gcloud compute firewall-rules describe fw-egress-deny-80-443-icmp
```

**Why are we doing this?**  
This egress deny rule blocks outbound traffic from VMs to specific destinations. Key concepts:

**Egress vs Ingress:**
- **Ingress**: Traffic coming INTO your VMs (we covered this in previous tutorials)
- **Egress**: Traffic going OUT FROM your VMs (this tutorial)

**Action: Deny:**
- Unlike previous tutorials where we used "Allow" rules
- "Deny" rules explicitly block traffic
- Deny rules take precedence over allow rules (important for security)

**Destination ranges:**
- Specifies where the traffic is trying to GO
- In ingress rules, we used "source ranges" (where traffic comes FROM)
- In egress rules, we use "destination ranges" (where traffic goes TO)

**Why block these specific ports?**
- **Port 80 (HTTP)**: Unencrypted web traffic
- **Port 443 (HTTPS)**: Encrypted web traffic
- **ICMP**: Network diagnostics (ping)
- Blocking these prevents the VM from accessing this website

**Use cases for egress deny rules:**
1. Block known malicious domains/IPs
2. Prevent data exfiltration to unauthorized destinations
3. Enforce compliance (e.g., prevent connections to certain countries)
4. Control cloud costs (block expensive external services)
5. Implement zero-trust networking (deny by default, allow specific destinations)

---

## Step-04: Perform Tests After Egress Rule Created

**What we do:**
```bash
# Reconnect to VM if disconnected
gcloud compute ssh --zone "us-central1-a" "myvm5-egress" --project "ania-levelupm"

# Run the same connectivity tests AFTER applying egress firewall rule
# Test HTTP (port 80) - should FAIL
telnet google.com 80
telnet wikipedia.org 80

# Test HTTPS (port 443) - should FAIL
telnet google.com 443
telnet wikipedia.org 443

# Test ICMP (ping) - should FAIL
ping -c 4 google.com
ping -c 4 wikipedia.org

# Alternative: Test using specific IP addresses from nslookup output
telnet 142.250.185.46 80
telnet 142.250.185.46 443
ping -c 4 142.250.185.46

telnet 208.80.154.224 80
telnet 208.80.154.224 443
ping -c 4 208.80.154.224

# Test connectivity to OTHER websites (should still work)
ping -c 4 yahoo.com
telnet yahoo.com 80
```

**Expected Observation:**
- ❌ Telnet tests to ports 80 and 443 to google.com and wikipedia.org should **FAIL**
- ❌ ICMP (ping) tests to google.com and wikipedia.org should **FAIL**
- ✅ Tests to other destinations (like yahoo.com) should still **SUCCEED**

**Detailed test results explanation:**

**For telnet tests:**
```bash
$ telnet google.com 80
Trying 142.250.185.46...
# Connection will hang or timeout - no response
# Press Ctrl+C to cancel

$ telnet wikipedia.org 443
Trying 208.80.154.224...
# Connection will hang or timeout - no response
# Press Ctrl+C to cancel
```

**For ping tests:**
```bash
$ ping -c 4 google.com
PING google.com (142.250.185.46) 56(84) bytes of data.
# No responses received - packets are blocked
--- google.com ping statistics ---
4 packets transmitted, 0 received, 100% packet loss, time 3067ms

$ ping -c 4 wikipedia.org
PING wikipedia.org (208.80.154.224) 56(84) bytes of data.
# No responses received - packets are blocked
--- wikipedia.org ping statistics ---
4 packets transmitted, 0 received, 100% packet loss, time 3067ms
```

**Why are we doing this?**  
This verification demonstrates:
- **Egress deny rules are working**: Traffic to the specified destination is blocked
- **Selective blocking**: Only the specified destination and ports are affected
- **Other traffic unaffected**: Connections to other destinations still work
- **Defense in depth**: Even if a VM is compromised, it can't communicate with blocked destinations

**Important security concept:** Egress deny rules protect against:
- Malware calling home to command-and-control servers
- Data exfiltration to unauthorized cloud storage
- Unauthorized API calls to external services
- Reconnaissance and lateral movement in network attacks

---

## Step-05: Clean Up Resources

**What we do:**
```bash
# Exit from VM if still connected
exit

# Delete firewall rule
gcloud compute firewall-rules delete fw-egress-deny-80-443-icmp --quiet

# List and Delete Compute Instance
gcloud compute instances list 
gcloud compute instances delete myvm5-egress \
    --zone=us-central1-a \
    --delete-disks=all \
    --quiet

# Verify cleanup
gcloud compute firewall-rules list --filter="network:vpc2-custom"
gcloud compute instances list
```

**Why are we doing this?**  
Complete cleanup:
- Removes the deny rule (restores normal egress connectivity)
- Deletes the VM instance to stop compute charges
- Removes persistent disks to stop storage charges
- Maintains a clean project environment

---

## Summary

In this tutorial, you learned:
- **Egress Rules**: Control outbound traffic from VMs to external destinations
- **Deny Actions**: How to explicitly block traffic (vs allow rules)
- **Destination Ranges**: Specifying where traffic is going (vs source ranges for ingress)
- **DNS Resolution**: Using nslookup to identify IP addresses for firewall rules
- **Testing Methodology**: Verify behavior before and after applying rules

**Key Concepts: Ingress vs Egress**

| Aspect | Ingress Rules | Egress Rules |
|--------|---------------|--------------|
| **Direction** | Traffic coming INTO VMs | Traffic going OUT FROM VMs |
| **Use "Source"** | Where traffic originates | Not typically used |
| **Use "Destination"** | Not typically used | Where traffic is going |
| **Common Use** | Allow external access to services | Control VM outbound connections |
| **Default Behavior** | Most traffic blocked | All traffic allowed |
| **Security Focus** | Protect VMs from external attacks | Prevent data exfiltration |

**Firewall Rule Priority and Actions:**

1. **Deny rules** are evaluated before allow rules (highest priority)
2. **Lower priority numbers** are evaluated first (1000 is standard)
3. **First match wins** - once a rule matches, evaluation stops
4. **Default behavior**:
   - Ingress: Implicit deny (block everything not explicitly allowed)
   - Egress: Implicit allow (allow everything not explicitly denied)

**Best Practices for Egress Rules:**

1. **Start with monitoring**:
   - Enable VPC Flow Logs to understand normal traffic patterns
   - Review logs before implementing deny rules
   - Avoid breaking legitimate application functionality

2. **Use specific destination ranges**:
   - Don't block entire regions unless necessary
   - Use /32 for single IPs, /24 for small subnets
   - Consider using Cloud DNS policies for domain-based controls

3. **Implement gradually**:
   - Test egress rules in development first
   - Use lower priorities initially (higher numbers like 2000)
   - Monitor for broken applications before enforcing stricter rules

4. **Document your rules**:
   - Include business justification in descriptions
   - Maintain a list of blocked destinations
   - Regular review process for rule relevance

5. **Consider Private Google Access**:
   - Allows VMs without external IPs to reach Google APIs
   - Reduces egress traffic to internet
   - Better security posture overall

**Common Egress Deny Scenarios:**

**1. Block malicious IPs:**
```bash
gcloud compute firewall-rules create block-malicious-ips \
    --network=vpc2-custom \
    --direction=EGRESS \
    --action=DENY \
    --rules=all \
    --destination-ranges=MALICIOUS_IP_1,MALICIOUS_IP_2 \
    --priority=100
```

**2. Block cryptocurrency mining pools:**
```bash
gcloud compute firewall-rules create block-mining-pools \
    --network=vpc2-custom \
    --direction=EGRESS \
    --action=DENY \
    --rules=tcp:3333,tcp:8333,tcp:9333 \
    --destination-ranges=0.0.0.0/0 \
    --priority=500
```

**3. Block unauthorized cloud providers:**
```bash
# Block egress to AWS IP ranges (example)
gcloud compute firewall-rules create block-aws-egress \
    --network=vpc2-custom \
    --direction=EGRESS \
    --action=DENY \
    --rules=all \
    --destination-ranges=52.0.0.0/8,54.0.0.0/8 \
    --priority=200
```

**4. Implement default-deny egress (advanced):**
```bash
# Deny all egress traffic by default
gcloud compute firewall-rules create deny-all-egress \
    --network=vpc2-custom \
    --direction=EGRESS \
    --action=DENY \
    --rules=all \
    --destination-ranges=0.0.0.0/0 \
    --priority=65534

# Then create allow rules for specific destinations with higher priority
gcloud compute firewall-rules create allow-google-apis \
    --network=vpc2-custom \
    --direction=EGRESS \
    --action=ALLOW \
    --rules=tcp:443 \
    --destination-ranges=199.36.153.8/30 \
    --priority=100
```

**Troubleshooting Egress Issues:**

1. **Check firewall logs**:
```bash
# View denied egress connections
gcloud logging read "resource.type=gce_subnetwork AND \
    jsonPayload.rule_details.action=DENY AND \
    jsonPayload.rule_details.direction=EGRESS" \
    --limit 50 \
    --format json
```

2. **Verify rule configuration**:
```bash
# Check destination ranges
gcloud compute firewall-rules describe RULE_NAME \
    --format='get(destinationRanges)'

# Check protocols and ports
gcloud compute firewall-rules describe RULE_NAME \
    --format='get(allowed,denied)'
```

3. **Test from VM**:
```bash
# Use traceroute to see where packets are dropped
traceroute -n DESTINATION_IP

# Use tcpdump to capture traffic
sudo tcpdump -i eth0 dst DESTINATION_IP
```

**Security Considerations:**

⚠️ **Important**: Egress deny rules are part of defense-in-depth but not a complete security solution:
- Combine with IAM policies
- Use VPC Service Controls for Google APIs
- Implement Private Service Connect where possible
- Regular security audits and log review
- Consider using Cloud Armor for additional protection

**Key Takeaway:** Egress firewall rules are essential for preventing data exfiltration and blocking unauthorized outbound connections. They work alongside ingress rules to provide comprehensive network security. Always test thoroughly and monitor logs to ensure rules don't break legitimate application functionality.
