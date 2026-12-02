# Run FreshFlow in GitHub Codespaces

This guide shows you how to run FreshFlow with Docker in GitHub Codespaces, which gives you a Linux machine in your browser, so you don't install anything on your own computer. The commands in step 5 use Codespaces settings, so they don't work on other Linux machines without changes. At the end, a test request creates a new row in your Notion table.

## Before you start

You need:

- A GitHub account with Codespaces. The free plan gives 120 core hours a month, which is about 60 hours on the default 2-core codespace.
- A web browser.
- An Anthropic API key.
- A Notion integration token. In Notion, this is called an internal integration secret.
- Two Notion tables, both shared with that integration. The column types must match the table below, or the **Save to Notion** node fails.
- The workflow file `docs/freshflow-workflow.json` in your repo.

| Table | Column | Type |
| --- | --- | --- |
| **FreshFlow Content Review** (results) | **Name** | Title (every Notion table has one) |
| | **Request** | Text |
| | **Status** | Select |
| | **Content** | Text |
| | **Attempts** | Number |
| | **Checker Notes** | Text |
| | **Translation** | Text |
| Error table (any name) | **Name** | Title |
| | **Request** | Text |
| | **Error details** | Text |

!!! warning "Keep your keys private"
    Paste your API key and your Notion token only into the credential boxes in n8n. Never put them in a file, in your repo, in the terminal, or in a screenshot. Treat your webhook path like a password too. You make your own path in step 10. Paste it only into n8n and into the terminal with `read -rs`, and never into a file or a screenshot.

## Steps

### 1. Open a Linux terminal

1. Open your FreshFlow repo on GitHub.
2. Select **Code**, then the **Codespaces** tab.
3. Select **Create codespace on main**.

A code editor opens in your browser. At the bottom you should see a terminal with a prompt that ends in `(main) $`.

### 2. Check that Docker is installed

In the terminal, run:

```bash
docker --version
```

You should see a line that starts with `Docker version`.

Then run:

```bash
docker ps
```

You should see only a header line (`CONTAINER ID` and `IMAGE`). An empty list means no container is running. If you see an error instead, close the terminal, open a new one, and run the command again.

### 3. Create a storage volume

A Docker volume is a storage space that stays on the machine after a container stops. n8n keeps your workflows and credentials in it. Run:

```bash
docker volume create n8n_data
```

You should see `n8n_data` printed on the next line.

### 4. Download n8n

Docker needs the n8n image, which is the packaged program. Run:

```bash
docker pull docker.n8n.io/n8nio/n8n
```

This takes 1 to 3 minutes. You should see many lines that end with `Pull complete`, and a last line that starts with `Status:`. If the image is already on the machine, the last line says `Status: Image is up to date`. This is also correct.

### 5. Start n8n

Run this as one line:

```bash
docker run -it --rm --name n8n -p 5678:5678 -e GENERIC_TIMEZONE=Asia/Kolkata -e TZ=Asia/Kolkata -e N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true -e N8N_RUNNERS_ENABLED=true -e N8N_PROXY_HOPS=1 -e WEBHOOK_URL="https://${CODESPACE_NAME}-5678.${GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN}/" -e N8N_EDITOR_BASE_URL="https://${CODESPACE_NAME}-5678.${GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN}/" -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

If you aren't in India, change the two timezone values (`GENERIC_TIMEZONE` and `TZ`) to your own, for example `Europe/London`.

Wait about 30 seconds. You should see a line that starts with `Version:` and the line `Editor is now accessible via`.

The terminal stays busy while n8n runs. Don't close it, and don't press **Ctrl + C**.

!!! note
    You may see notices about settings that will change in a future version. They aren't errors. A pop-up may say that port 5678 is available. Close the pop-up. Don't select **Make Public**.

### 6. Open n8n in your browser

1. In the panel at the bottom, select the **Ports** tab.
2. Find port 5678. Check that **Visibility** says **Private**.
3. Hover over the address and select the globe icon (**Open in Browser**).

    You should see the page **Set up owner account**.

4. Enter your email, your name, and a new password. This account lives only inside your own n8n.
5. Select **Next**. If n8n asks questions about you, select **Get started**. If it offers a free license key, select **Skip**.

    You should see the n8n home page with an empty list of workflows.

### 7. Import the workflow

1. In the left menu, select **+**, then **Workflow**.
2. Select the three dots (**...**) next to the workflow name, then **Import from URL**.
3. Enter this address:

        https://raw.githubusercontent.com/karicherlamahesh-hub/freshflow-ai-content-pipeline/main/docs/freshflow-workflow.json

If you use your own copy of the repo, replace `karicherlamahesh-hub` with your GitHub username. The repo must be public, or the address won't open.

You should see the workflow with 11 nodes: **Webhook**, **Content request form**, **Writer**, **Parse writer output**, **Checker**, **Parse checker result**, **Set final status**, **Translator**, **Parse translation**, **Save to Notion**, and **Save error to Notion**. Some nodes have a red mark because they have no credentials yet.

### 8. Add your credentials

1. Open the **Writer** node.
2. Next to **Credential**, select **Connect to Anthropic**, then create a new credential.
3. Paste your API key into **API Key** and select **Save**.
4. Open the **Checker** node and the **Translator** node. In each one, select the same credential from the **Credential** list.
5. Open **Save to Notion**. Open the **Credential** list, select **Create new credential**, paste your token into **Internal Integration Secret** and select **Save**.
6. Open **Save error to Notion** and select the same Notion credential from the **Credential** list.
7. Press **Ctrl + S**.

You should see no red marks on the nodes.

### 9. Choose your Notion tables

The workflow file points to the author's Notion tables, which you can't open. Choose your own tables instead.

1. Open the **Save to Notion** node.
2. In the table list, select your **FreshFlow Content Review** table. If the list is empty, share the table with your integration in Notion, then reopen the node.
3. Close the node.
4. Open the **Save error to Notion** node.
5. In the table list, select your error table.
6. Close the node and press **Ctrl + S**.

You should see the name of each table in its node.

### 10. Set your webhook path

The workflow file has the placeholder path `your-webhook-path`. Everyone who reads this guide knows it, so replace it with a path of your own before you publish.

1. In the terminal panel, select the **+** icon to open a second terminal.
2. In the second terminal, run:

        cat /proc/sys/kernel/random/uuid

    You should see an ID of 36 characters, in the form `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`.

3. Highlight the ID, then press **Ctrl + Shift + C**. Don't take a screenshot of it.
4. In n8n, open the **Webhook** node.
5. In the **Path** box, press **Ctrl + A**, then **Ctrl + V**. Close the node.
6. Press **Ctrl + S**.

### 11. Publish the workflow

If you see the **Publish** button at the top right, select it.

In a codespace you may see **Connection lost** instead of the **Publish** button. If that happens, publish the workflow from the command line:

1. Go to the second terminal that you opened in step 10.
2. Run:

        ID=$(docker exec n8n n8n list:workflow | cut -d'|' -f1)
        docker exec n8n n8n publish:workflow --id="$ID"

You should see a line that starts with `Publishing workflow with ID:`.

The list command prints one line for each workflow, in the form `ID|name`. The first command keeps only the part before the `|`. If you have more than one workflow, run `docker exec n8n n8n list:workflow` on its own, copy the ID of your FreshFlow workflow, and use it in place of `"$ID"`.

### 12. Save your webhook path

Your workflow starts when a request reaches its webhook. You send the request from the terminal, so you need the path.

1. In n8n, open the **Webhook** node.
2. In the **Path** box, press **Ctrl + A**, then **Ctrl + C**. Close the node.
3. In the second terminal, run:

        read -rs P

4. Press **Ctrl + Shift + V** once to paste, then press **Enter**. Nothing shows on screen.
5. Check the length:

        echo -n "$P" | wc -c

You should see `36`, because the ID from step 10 has 36 characters. If you used a path of your own, you see a different number, and that is fine.

## Check that it works

### Send a test request

In the second terminal, the one where you ran `read -rs P`, run this as one line. The variable `P` exists only in that terminal.

```bash
curl -s -w "\nHTTP %{http_code}\n" -X POST "http://localhost:5678/webhook/$P" -H "Content-Type: application/json" -d '{"request":"Write a short LinkedIn post about FreshFlow batch tracking"}'
```

You should see:

```text
{"message":"Workflow was started"}
HTTP 200
```

This means the workflow started. It isn't finished yet. Wait 1 to 2 minutes.

### Check the result in Notion

Open your **FreshFlow Content Review** table. A new row should appear with your request.

| Status | What it means |
| --- | --- |
| Approved | The **Checker** node passed the draft. |
| Refused | The **Writer** node refused, because the request has no facts to work from or can't be written safely. |
| Needs human review | The **Checker** node failed the draft, for example because of a claim with no source. |

The request above has no product facts, so the status should be **Refused**. This is the correct result. It shows that FreshFlow refuses to invent facts.

If no new row appears after 2 minutes, or if any step fails, read the [Troubleshooting guide](troubleshooting.md).

## Clean up

When you finish, do these steps:

1. In the second terminal, run `unset P` to remove the webhook path from memory.
2. In the first terminal, press **Ctrl + C** to stop n8n. Your workflow stays in the `n8n_data` volume.
3. Stop your codespace. Open the [GitHub Codespaces page](https://github.com/codespaces), select the three dots next to your codespace, and select **Stop codespace**. This saves your free hours.

To use FreshFlow again later, open the codespace from the same page and start n8n again with the command from step 5. Then repeat step 12, because the variable `P` is gone after you stop.

For next steps, read the [API quick start](api-quick-start.md) and the [API reference](api-reference.md).
