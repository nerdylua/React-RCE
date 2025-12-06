# CVE-2025-55182 - React Server Components RCE

A collection of scripts and tools I gathered and tweaked while learning about CVE-2025-55182 and CVE-2025-66478 - the RCE vulnerabilities in React Server Components / Next.js App Router. Most of this comes from existing research and PoCs out there, I just put it together in one place to help me understand how the exploit works.

**Affected Versions:**
- Next.js 14.3.0-canary.77 through 15.0.4 / 15.1.8 / 16.0.6 (unpatched)
- React 19.0.0 through 19.2.0

## Requirements

```bash
pip install -r requirements.txt
```

## Files

### testing-poc.py

A barebones PoC that sends a crafted payload to exploit the insecure deserialization. Good starting point to understand the core mechanics.

```bash
python testing-poc.py <target_url> <command>
```

**Example:**
```bash
python testing-poc.py http://localhost:3000 "whoami"
```

### another-poc.py

A different approach using prototype pollution. This one extracts command output via error digest.

```bash
python another-poc.py <target_url> <command>
```

**Example:**
```bash
python another-poc.py http://localhost:3000 "id"
```

### scanner.py

A more fleshed out scanner with proper detection logic and extra features. Run it with the help flag to see what it can do.

```bash
python scanner.py --help
```

## Chrome Extension

A browser extension for easier testing. Located in the `extension/` folder.

**Installation:**
1. Open Chrome and navigate to `chrome://extensions`
2. Enable "Developer mode" (toggle in top right)
3. Click "Load unpacked"
4. Select the `extension` folder

## Test Server

A vulnerable Next.js app in `nextjs-test-server/` for local testing. Makes it easier to experiment safely without needing an external target.

```bash
cd nextjs-test-server
npm install
npm run dev
```

This starts a local server on `http://localhost:3000` running Next.js 16.0.6 with React 19.2.0.

## Disclaimer

These tools are for educational purposes and authorized security testing only. Please don't use them against systems you don't have permission to test.