*This project has been created as part of the 42 curriculum by mzougari.*

# NetPractice

## Description

NetPractice is a practical, hands-on project designed to teach the fundamentals of computer networking. The goal is to make a series of non-functioning, simulated small-scale networks work correctly by fixing IP addresses, subnet masks, routes, and gateways on hosts and routers.

The project consists of 10 progressively more difficult levels, each presenting a broken network diagram with one or more objectives (e.g., "host A must be able to communicate with host C"). Using the training interface, the unshaded configuration fields must be adjusted until every objective in the level shows a valid status.

Through this project, the following concepts are practiced:
- Reading and building TCP/IP network diagrams
- Assigning valid IP addresses and subnet masks to interfaces
- Configuring default gateways and static routes
- Understanding how routers forward packets between subnets
- Diagnosing connectivity issues using the interface's logs

## Instructions

### Running the training interface

1. Download and extract the project archive into a folder of your choice.
2. From that folder, run the provided shell script:
   ```bash
   ./run.sh
   ```
   This launches a local web server and opens the training interface in your default web browser.
3. If `run.sh` does not work, start the server manually:
   ```bash
   python3 -m http.server 49242
   ```
   Then open `http://localhost:49242` in your browser (or whichever port you chose).
4. On the welcome screen, enter your intranet login (`mzougari`) in the **Training** tab and click **Start!** to load your personal configuration. The **Evaluation** tab can be used to generate a random configuration for practice/evaluation purposes.

### Solving a level

- Each level displays a network diagram with editable (unshaded) fields for IP addresses, subnet masks, and routes.
- The objective(s) to reach are shown at the top of the window.
- Click **Check again** to verify the current configuration.
- Use the logs at the bottom of the page to understand why a configuration fails (e.g., missing gateway, invalid IP, no matching route).
- Once a level is solved, click **Get my config** to export the configuration file for that level, then click **Next level** to continue.

### Submission requirements

- Enter your login (`mzougari`) in the training interface before exporting any configuration — this is mandatory.
- Export one configuration file per level using the **Get my config** button (10 files total, one per level).
- Place all 10 exported configuration files at the root of this repository.
- Double-check file names before submitting, since only the files present in the repository are evaluated during the defense.

## Resources

Networking concepts studied for this project:
- **TCP/IP addressing**  how IP addresses identify hosts on a network
- **Subnet masks**  how they define network vs. host portions of an address
- **Default gateways**  how traffic is forwarded outside the local subnet
- **Routers and switches**  their role in connecting and segmenting networks
- **OSI model**  the layered model used to describe network communication
- **TCP/UDP** transport layer protocols and their differences

References used:
- [TCP/IP & Subnetting explained (video)](https://youtu.be/Nnv36wG_iCI?si=rQ7_kUL_bwwjw_YG)
- [Subnetting tutorial (video)](https://youtu.be/uQbr9d1C9sA?si=ODsZezhE3yqWyT1_)
- [Routing basics (video)](https://youtu.be/GZu-yacJpTY?si=hsc3vmYq4njbHmrM)
- [Default gateway explained (video)](https://youtu.be/LCTZ1kJvC70?si=PxBuiMLLaxi2m-E7)
- [Router/switch configuration (video)](https://youtu.be/ClXJcwg_JCk?si=9ELTdiwqyUihq65T)
- [IP addressing fundamentals (video)](https://youtu.be/Nqm7JbM0i9k?si=ZXlQmkUOZd-OhcUE)
- [Networking basics (video)](https://youtu.be/MXxamF0KXyU?si=lf7rQOui5tsyaxnu)
- [OSI model explained (video)](https://youtu.be/61kRxdZ5p-o?si=M2-QIfdHCsLDXg53)
- [TCP vs UDP — W3Schools](https://www.w3schools.com/cybersecurity/cybersecurity_network_transport.php)

### AI usage

AI (Claude) was used only to draft and format this README.md file structuring the required sections (Description, Instructions, Resources) and wording them clearly based on the project subject and the information I provided (username, resource links, and project requirements). AI was not used to solve any of the NetPractice levels themselves, all network configurations were solved manually to ensure full understanding of TCP/IP addressing, routing, and gateway concepts, as required for the defense.
