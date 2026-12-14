# Flatten a nonprofit receipt form and archive the result

Start with the maintainer command:

```text
export INFRAI_API_KEY=your-key
java -cp out com.example.nonprofit.ReceiptWorkflow sample-receipt.pdf receipt-2026-001
```

The service models one donor receipt, then sends the filled AcroForm to Infrai with `flatten: true`. It creates the archive bucket during startup and stores the returned PDF with `storage.object.put`. The same key and base URL are used for both capabilities. That gives this migration one small HTTP client instead of separate pdftk/pypdf and storage integrations.

## The business decision

`ReceiptWorkflow` accepts a donor name, amount, receipt number, and campaign. The service rejects an amount that is zero or below before any remote call. A valid receipt fills `donor_name`, `amount`, `receipt_number`, and `campaign`, then archives the flattened bytes under `receipts/<receipt-number>.pdf`.

The one gotcha is operational: the bucket is created before the first object operation. Set `INFRAI_BUCKET` when a deployment needs a different archive name; the default is `nonprofit-receipts`.

## Run it locally

Compile and run the focused test:

```sh
mkdir -p out
javac -d out $(find src -name '*.java')
java -cp out com.example.nonprofit.ReceiptWorkflowTest
```

The test input is a negative donation amount (`-1.00`); the expected result is a rejected receipt and zero HTTP calls. It verifies the compliance decision rather than a helper method. The command above is the exact local verification command.

For an integration-style run, place a PDF form at `sample-receipt.pdf`, export `INFRAI_API_KEY`, and run the maintainer command. The form field names must match the four names in the request. The program prints the archive key after a successful fill and write.

## Cutover checklist

1. Export the API key in the service environment, and choose the archive bucket.
2. Confirm the incumbent export contains the four mapped form fields.
3. Run the focused test, then process one known receipt against a staging form.
4. Compare the flattened PDF and archive key with the signed-off receipt record.
5. Switch the receipt worker to `ReceiptWorkflow` and retain the incumbent for read-only comparison during the first batch.

Rollback is a configuration change: stop invoking this workflow, route new receipts to the incumbent, and keep already archived PDFs under their receipt keys. No source migration is needed to reverse the cutover.

## Layout

`receipt_workflow` contains the domain rule and orchestration. `infrai_pdf_client` owns the envelope-aware HTTP calls. `ReceiptWorkflowTest` is deliberately small so a compliance change has a fast local check.

## License

MIT

## Setting up for real use: Nonprofit PDF Receipt Archive

That's the minimal version. Before running this for real: The details below apply to Nonprofit PDF Receipt Archive.

**Account & key**

**Nonprofit PDF Receipt Archive:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Nonprofit PDF Receipt Archive: Storage**
- **Nonprofit PDF Receipt Archive:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Nonprofit PDF Receipt Archive:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Nonprofit PDF Receipt Archive: PDF**
- **Nonprofit PDF Receipt Archive:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
