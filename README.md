# MaRGE for Pulserver

Browser console for the
[Pulserver virtual scanner](https://github.com/pulserver/pulserver-virtual-scanner),
based on [MaRGE](https://github.com/josalggui/MaRGE), the MaRCoS Graphical
Environment.

**[Open the console](https://pulserver.github.io/MaRGE/)**

The browser hosts the interface. A local Docker service designs sequences,
simulates acquisition and reconstructs the images. The scanner settings and
plugin directories are selected on the landing page.

![MaRGE interface](marge/resources/images/main_clean.png)

## Starting an exam

1. Install and start [Docker Desktop](https://www.docker.com/products/docker-desktop/)
   or a supported Docker Engine.
2. Open the console page, select the scanner settings and download its launcher.
3. Run the launcher and follow the page's connection status.
4. Open MaRGE, create an exam and prescribe an acquisition from the Custom tab.
5. Acquire the sequence and inspect the reconstructed images and scan history.

The launcher downloads the configured container image, starts the local service
and connects the browser to it. Its image and command must match the released
virtual-scanner backend. See [web/README.md](web/README.md) for the launcher,
ports, plugin directories, exam workflow and browser limitations.

## Building the browser interface

```bash
git clone https://github.com/pulserver/MaRGE.git
cd MaRGE
python web/build.py
python -m http.server 8000 --directory web/dist
```

Open `http://127.0.0.1:8000/index.html` with a compatible console service running.
The build downloads the browser runtime and dependencies. The Browser workflow
and [web/README.md](web/README.md) describe integration testing.

## Upstream MaRGE

MaRGE was developed for the MaRCoS MRI research system. Its desktop installation,
hardware setup and original sequence workflows are documented in the
[upstream repository](https://github.com/josalggui/MaRGE) and
[wiki](https://github.com/josalggui/MaRGE/wiki).

This fork's browser mode uses Pulserver sequence and reconstruction services.
It does not drive MaRCoS hardware. Credit for the graphical environment and
MaRCoS integration belongs to the upstream contributors.

## License

See [LICENSE](LICENSE). The browser build includes Qt/PyQt dependencies under
GPLv3; [web/README.md](web/README.md) records the browser dependency licences.
