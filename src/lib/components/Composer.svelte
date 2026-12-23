<script lang="ts">
  import { onMount, untrack } from "svelte";
  import { getCurrentWebview } from "@tauri-apps/api/webview";
  import {
    Bold,
    BrainCircuit,
    Check,
    ChevronDown,
    ImagePlus,
    Italic,
    Link2,
    List,
    ListOrdered,
    Paperclip,
    Palette,
    RemoveFormatting,
    PenLine,
    Send,
    WandSparkles,
    Underline,
    X
  } from "lucide-svelte";
  import { api } from "../api";
  import AttachmentIcon from "./AttachmentIcon.svelte";
  import {
    appendSignature,
    base64ByteLength,
    composeFocusTarget,
    contactMatches,
    htmlToPlainText,
    recipientProblem,
    recipientToken,
    readFileAsBase64,
    replaceRecipientToken,
    replyAllRecipients,
    replyReferences,
    sanitizeComposeHtml,
    signatureHtml,
    splitRecipients,
    textToHtml
  } from "../compose";
  import { formatFullDate } from "../format";
  import { formatBytes } from "../reader";
  import { appearance } from "../stores/appearance.svelte";
  import type {
    Account,
    Attachment,
    AttachmentUpload,
    ComposeInput,
    ComposeMode,
    Contact,
    Draft,
    InlineImageUpload,
    MessageDetail
  } from "../types";

  let {
    mode,
    source = null,
    draft = null,
    initialTo = "",
    accounts,
    onClose,
    onSent
  }: {
    mode: ComposeMode;
    source?: MessageDetail | null;
    draft?: Draft | null;
    initialTo?: string;
    accounts: Account[];
    onClose: () => void;
    onSent: (accountId: number) => void;
  } = $props();

  const MAX_BYTES = 25 * 1024 * 1024;
  const COLORS = ["#e5484d", "#f5a524", "#30a46c", "#0b57d0", "#8e4ec6", "#111111"];
  const sourceMessage = untrack(() => source?.message ?? null);

  function initialAccountId(): number {
    return draft?.accountId ?? sourceMessage?.account_id ?? accounts[0]?.id ?? 0;
  }

  function ownAddresses(accountId: number): string[] {
    const account = accounts.find((candidate) => candidate.id === accountId);
    return [account?.email, account?.username].filter(
      (value): value is string => Boolean(value)
    );
  }

  function initialToField(): string {
    if (draft) return draft.toAddrs.join(", ");
    if (initialTo.trim()) return initialTo.trim();
    if (mode === "reply-all" && sourceMessage) {
      return replyAllRecipients(
        sourceMessage,
        ownAddresses(sourceMessage.account_id)
      ).to.join(", ");
    }
    if (mode === "new" || mode === "forward" || !sourceMessage) return "";
    return sourceMessage.from_addr;
  }

  function initialCc(): string {
    if (draft) return draft.ccAddrs.join(", ");
    if (mode !== "reply-all" || !sourceMessage) return "";
    return replyAllRecipients(
      sourceMessage,
      ownAddresses(sourceMessage.account_id)
    ).cc.join(", ");
  }

  function initialSubject(): string {
    if (draft) return draft.subject;
    if (!sourceMessage) return "";
    const value = sourceMessage.subject.trim();
    if (!value) return "";
    if (mode === "forward") {
      return /^fwd:/i.test(value) ? value : `Fwd: ${value}`;
    }
    if (mode === "reply" || mode === "reply-all") {
      return /^re:/i.test(value) ? value : `Re: ${value}`;
    }
    return value;
  }

  function htmlText(html: string | null | undefined): string {
    if (!html) return "";
    return new DOMParser().parseFromString(html, "text/html").body.textContent?.trim() ?? "";
  }

  function forwardedBody(): string {
    if (!sourceMessage) return "";
    const text = source?.text_body?.trim() || htmlText(source?.html_body);
    return [
      "",
      "",
      "---------- Forwarded message ----------",
      `From: ${sourceMessage.from_name.trim() || sourceMessage.from_addr}`,
      `Date: ${formatFullDate(sourceMessage.date, appearance.timeFormat)}`,
      `Subject: ${sourceMessage.subject.trim() || "(no subject)"}`,
      `To: ${sourceMessage.to_addrs.join(", ") || "me"}`,
      "",
      text
    ].join("\n");
  }

  function initialBody(): string {
    if (draft) return draft.body;
    return mode === "forward" ? forwardedBody() : "";
  }

  function signatureFor(accountId: number): string {
    const account = accounts.find((candidate) => candidate.id === accountId);
    if (!account?.signature.trim()) return "";
    return signatureHtml(account.signature, account);
  }

  function signatureOnNew(accountId: number): boolean {
    return (
      accounts.find((candidate) => candidate.id === accountId)
        ?.signature_on_new ?? true
    );
  }

  function currentSignature(): string {
    return (
      bodyInput?.querySelector<HTMLElement>("[data-auramail-signature]")
        ?.outerHTML ?? ""
    );
  }

  function textWithoutSignature(): string {
    if (!bodyInput) return body;
    const clone = bodyInput.cloneNode(true) as HTMLElement;
    clone.querySelector("[data-auramail-signature]")?.remove();
    return htmlToPlainText(clone.innerHTML);
  }

  function updateSignature(accountId: number, force = false) {
    if (!bodyInput) return;
    const signature = captureImages(signatureFor(accountId));
    const existing = bodyInput.querySelector<HTMLElement>(
      "[data-auramail-signature]"
    );
    if (existing) {
      if (signature) {
        existing.outerHTML = signature;
      } else {
        existing.remove();
      }
      syncBody();
      return;
    }
    if (!signature) return;
    if (!force && !signatureOnNew(accountId)) return;
    bodyInput.innerHTML = appendSignature(bodyInput.innerHTML, signature);
    syncBody();
  }

  function initialHtml(): string {
    if (draft?.bodyHtml) return draft.bodyHtml;
    const html = textToHtml(initialBody());
    const signature = signatureOnNew(initialAccountId())
      ? captureImages(signatureFor(initialAccountId()))
      : "";
    const body = html || '<div data-auramail-body="true"><br></div>';
    return appendSignature(body, signature);
  }

  function threadId(): string | null {
    if (!sourceMessage?.message_id) return null;
    const value = sourceMessage.message_id.trim();
    if (!value) return null;
    return value.startsWith("<") && value.endsWith(">") ? value : `<${value}>`;
  }

  const inReplyTo = untrack(
    () =>
      draft?.inReplyTo ??
      (mode === "reply" || mode === "reply-all" ? threadId() : null)
  );
  const references = untrack(() => {
    if (draft?.references) return draft.references;
    if (mode !== "reply" && mode !== "reply-all") return null;
    return replyReferences(threadId(), sourceMessage?.references ?? null);
  });

  let accountId = $state(initialAccountId());
  let to = $state(initialToField());
  let cc = $state(initialCc());
  let subject = $state(initialSubject());
  let body = $state(initialBody());
  // Declared before initialHtml(): a signature with an inline image is captured
  // while the initial markup is built, so the state must already exist.
  let inlineImages = $state<InlineImageUpload[]>(
    untrack(() => draft?.inlineImages.map((image) => ({ ...image })) ?? [])
  );
  const initialMarkup = initialHtml();
  let bodyHtml = $state(captureImages(initialMarkup));
  let attachments = $state<AttachmentUpload[]>(
    untrack(() => draft?.attachments.map((attachment) => ({ ...attachment })) ?? [])
  );
  /// A forward carries the source message's files by reference only: chips
  /// render the metadata rows instantly, removals accumulate in
  /// `forwardExcluded`, and the backend splices the raw MIME parts at send.
  let forwardFrom = $state<number | null>(
    untrack(() =>
      draft ? draft.forwardFrom : mode === "forward" ? (sourceMessage?.id ?? null) : null
    )
  );
  let forwardExcluded = $state<number[]>(untrack(() => draft?.forwardExcluded ?? []));
  let carried = $state<Attachment[]>(
    untrack(() =>
      draft
        ? draft.forwardAttachments.map((attachment) => ({ ...attachment }))
        : mode === "forward" && source
          ? source.attachments.map((attachment) => ({ ...attachment }))
          : []
    )
  );
  let draftId = $state<number | null>(untrack(() => draft?.id ?? null));
  let dirty = $state(untrack(() => mode !== "new" && !draft));
  let changeCount = 0;
  let sending = $state(false);
  let saving = $state(false);
  let dropping = $state(false);
  let dragDepth = 0;
  // Set once the native drop listener is attached: in the desktop app the OS
  // drop never reaches the DOM, and the DOM handler must not act on it.
  let nativeDrop = false;
  let closePending = false;
  let error = $state<string | null>(null);
  let fileInput: HTMLInputElement | null = null;
  let imageInput: HTMLInputElement | null = null;
  let bodyInput = $state<HTMLDivElement | null>(null);
  let toInput = $state<HTMLInputElement | null>(null);
  let fromOpen = $state(false);
  let colorOpen = $state(false);
  let aiOpen = $state(false);
  let aiInstruction = $state("");
  let aiBusy = $state(false);
  let aiError = $state<string | null>(null);
  let aiPreview = $state("");
  let linkOpen = $state(false);
  let linkUrl = $state("");
  let linkError = $state<string | null>(null);
  let linkPosition = $state<{ left: number; top: number } | null>(null);
  let linkInput = $state<HTMLInputElement | null>(null);
  let suggestions = $state<Contact[]>([]);
  let contactRequest = 0;
  let contactTimer: ReturnType<typeof setTimeout> | undefined;
  let suggestOpen = $state(false);
  let suggestIndex = $state(0);
  let savedRange: Range | null = null;

  let title = $derived(
    draft
      ? "Draft"
      : mode === "reply"
        ? "Reply"
        : mode === "reply-all"
          ? "Reply all"
          : mode === "forward"
            ? "Forward"
            : "New message"
  );
  let totalBytes = $derived(
    attachments.reduce(
      (sum, attachment) => sum + base64ByteLength(attachment.data),
      0
    ) +
      inlineImages.reduce((sum, image) => sum + base64ByteLength(image.data), 0) +
      carried.reduce((sum, attachment) => sum + attachment.size, 0)
  );
  let currentAccount = $derived(
    accounts.find((account) => account.id === accountId) ?? null
  );
  let recipientQuery = $derived(recipientToken(to));
  let visibleSuggestions = $derived(
    suggestOpen ? contactMatches(suggestions, recipientQuery) : []
  );

  function markDirty() {
    dirty = true;
    changeCount += 1;
  }

  function editorHtml(): string {
    return bodyInput?.innerHTML ?? bodyHtml;
  }

  function editorText(): string {
    return htmlToPlainText(editorHtml()) || body.trim();
  }

  function syncBody() {
    if (!bodyInput) return;
    bodyHtml = bodyInput.innerHTML;
    body = htmlToPlainText(bodyHtml);
    markDirty();
  }

  function outgoingHtml(): string {
    const template = document.createElement("div");
    template.innerHTML = editorHtml();
    template.querySelectorAll<HTMLImageElement>("img[data-inline-id]").forEach((image) => {
      const id = image.dataset.inlineId;
      if (id) image.setAttribute("src", `cid:${id}`);
    });
    return template.innerHTML;
  }

  function payload(send: boolean): ComposeInput {
    return {
      accountId,
      to: splitRecipients(to),
      cc: splitRecipients(cc),
      subject: subject.trim(),
      body: editorText(),
      htmlBody: send ? outgoingHtml() : editorHtml(),
      inlineImages,
      inReplyTo,
      references,
      attachments,
      forwardFrom,
      forwardExcluded
    };
  }

  function errorMessage(value: unknown): string {
    if (typeof value === "string") return value;
    if (value instanceof Error) return value.message;
    return "Something went wrong";
  }

  function captureSelection() {
    const selection = window.getSelection();
    if (!selection || selection.rangeCount === 0 || !bodyInput) return;
    const range = selection.getRangeAt(0);
    if (bodyInput.contains(range.commonAncestorContainer)) {
      savedRange = range.cloneRange();
    }
  }

  function restoreSelection() {
    if (!bodyInput) return;
    bodyInput.focus();
    if (!savedRange) return;
    const selection = window.getSelection();
    if (!selection) return;
    selection.removeAllRanges();
    selection.addRange(savedRange);
  }

  function insertHtml(html: string) {
    restoreSelection();
    document.execCommand("insertHTML", false, html);
    syncBody();
    captureSelection();
  }

  function format(command: string, value?: string) {
    restoreSelection();
    document.execCommand(command, false, value);
    syncBody();
    captureSelection();
  }

  function closeLinkPopover(): void {
    linkOpen = false;
    linkError = null;
  }

  function openLinkPopover(event: MouseEvent): void {
    if (linkOpen) {
      closeLinkPopover();
      return;
    }
    captureSelection();
    const selection = window.getSelection();
    const node = selection?.anchorNode;
    const element =
      node?.nodeType === Node.ELEMENT_NODE
        ? (node as Element)
        : node?.parentElement ?? null;
    const anchor = element?.closest("a");
    linkUrl =
      anchor && bodyInput?.contains(anchor)
        ? (anchor.getAttribute("href") ?? "")
        : "";
    linkError = null;
    aiOpen = false;
    colorOpen = false;
    const rect = (event.currentTarget as HTMLElement).getBoundingClientRect();
    const width = 330;
    const gap = 10;
    linkPosition = {
      left: Math.max(
        gap,
        Math.min(rect.left, window.innerWidth - width - gap)
      ),
      top: rect.bottom + 8
    };
    linkOpen = true;
    requestAnimationFrame(() => linkInput?.focus());
  }

  function applyLink(): void {
    const value = linkUrl.trim();
    if (!value) {
      linkError = "Enter a URL for the link.";
      return;
    }
    const href = /^(https?:\/\/|mailto:)/i.test(value)
      ? value
      : /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)
        ? `mailto:${value}`
        : /^[^\s]+\.[^\s]+$/.test(value)
          ? `https://${value}`
          : "";
    if (!href) {
      linkError = "Use an http://, https://, or mailto: URL.";
      return;
    }
    const selected = savedRange?.toString().trim() ?? "";
    if (selected) {
      format("createLink", href);
    } else {
      const anchor = document.createElement("a");
      anchor.href = href;
      anchor.textContent = href;
      insertHtml(anchor.outerHTML);
    }
    closeLinkPopover();
  }

  function preventToolbarBlur(event: MouseEvent) {
    event.preventDefault();
  }

  function newContentId(): string {
    if (typeof crypto !== "undefined" && "randomUUID" in crypto) {
      return crypto.randomUUID();
    }
    return `inline-${Date.now()}-${Math.random().toString(36).slice(2)}`;
  }

  function dataImage(value: string): { mimeType: string; data: string } | null {
    const match = value.match(/^data:(image\/[a-z0-9.+-]+);base64,(.+)$/i);
    if (!match) return null;
    return { mimeType: match[1], data: match[2] };
  }

  function captureImages(html: string): string {
    const template = document.createElement("div");
    template.innerHTML = html;
    template.querySelectorAll<HTMLImageElement>("img").forEach((image) => {
      const src = image.getAttribute("src") ?? "";
      const parsed = dataImage(src);
      if (!parsed) return;
      const contentId = image.dataset.inlineId || newContentId();
      image.dataset.inlineId = contentId;
      if (!inlineImages.some((candidate) => candidate.contentId === contentId)) {
        inlineImages = [
          ...inlineImages,
          {
            name: `pasted-${inlineImages.length + 1}.${
              (parsed.mimeType.split("/")[1] || "png").split("+")[0]
            }`,
            mimeType: parsed.mimeType,
            data: parsed.data,
            contentId
          }
        ];
      }
    });
    return template.innerHTML;
  }

  function fileUrlPath(value: string): string {
    const trimmed = value.trim();
    if (!trimmed.toLowerCase().startsWith("file://")) return "";
    try {
      const url = new URL(trimmed);
      const path = decodeURIComponent(url.pathname);
      // file:///C:/Users/me/image.png arrives as /C:/Users/me/image.png.
      return /^\/[A-Za-z]:\//.test(path) ? path.slice(1) : path;
    } catch {
      return "";
    }
  }

  /// WebKit can expose a copied image only as HTML with a file:// source.
  /// Read those bytes through the same backend path used for native drops,
  /// then let captureImages create the inline CID upload.
  async function captureLocalImages(html: string): Promise<string> {
    const template = document.createElement("div");
    template.innerHTML = html;
    const images = Array.from(
      template.querySelectorAll<HTMLImageElement>("img")
    );
    const local = images.flatMap((image) => {
      const path = fileUrlPath(image.getAttribute("src") ?? "");
      return path ? [{ image, path }] : [];
    });
    if (local.length === 0) return template.innerHTML;

    const uploads: Array<AttachmentUpload | undefined> = [];
    for (const candidate of local) {
      try {
        const [upload] = await api.readAttachmentPaths([candidate.path]);
        uploads.push(upload);
      } catch (caught) {
        error = errorMessage(caught);
        uploads.push(undefined);
      }
    }
    local.forEach((candidate, index) => {
      const upload = uploads[index];
      if (!upload || !upload.mimeType.startsWith("image/")) return;
      candidate.image.setAttribute(
        "src",
        `data:${upload.mimeType};base64,${upload.data}`
      );
      if (!candidate.image.getAttribute("alt")) {
        candidate.image.setAttribute("alt", upload.name);
      }
    });
    return template.innerHTML;
  }

  async function addInlineImage(file: File) {
    if (totalBytes + file.size > MAX_BYTES) {
      error = "Attachments exceed the 25 MB limit.";
      return;
    }
    const data = await readFileAsBase64(file);
    const contentId = newContentId();
    inlineImages = [
      ...inlineImages,
      {
        name: file.name || `pasted-${inlineImages.length + 1}.png`,
        mimeType: file.type || "image/png",
        data,
        contentId
      }
    ];
    const extension = (file.type.split("/")[1] || "png").replace("jpeg", "jpg");
    const name = file.name || `pasted-${inlineImages.length}.${extension}`;
    insertHtml(
      `<img src="data:${file.type || "image/png"};base64,${data}" data-inline-id="${contentId}" alt="${name.replace(/"/g, "")}">`
    );
  }

  async function addFiles(files: File[]) {
    let total = totalBytes;
    for (const file of files) {
      if (total + file.size > MAX_BYTES) {
        error = "Attachments exceed the 25 MB limit.";
        return;
      }
      const data = await readFileAsBase64(file);
      attachments = [
        ...attachments,
        {
          name: file.name,
          mimeType: file.type || "application/octet-stream",
          data
        }
      ];
      total += file.size;
      markDirty();
    }
  }

  /// Attachments read from disk by the backend, for drops that only expose
  /// file paths to the webview.
  function addUploads(uploads: AttachmentUpload[]) {
    let total = totalBytes;
    const next = [...attachments];
    for (const upload of uploads) {
      const size = base64ByteLength(upload.data);
      if (total + size > MAX_BYTES) {
        error = "Attachments exceed the 25 MB limit.";
        break;
      }
      next.push(upload);
      total += size;
    }
    if (next.length === attachments.length) return;
    attachments = next;
    markDirty();
  }

  async function onFileChange(event: Event) {
    const input = event.currentTarget as HTMLInputElement;
    const files = Array.from(input.files ?? []);
    input.value = "";
    await addFiles(files);
  }

  async function onImageChange(event: Event) {
    const input = event.currentTarget as HTMLInputElement;
    const files = Array.from(input.files ?? []);
    input.value = "";
    for (const file of files) await addInlineImage(file);
  }

  async function onPaste(event: ClipboardEvent) {
    const clipboard = event.clipboardData;
    if (!clipboard) return;
    const files = Array.from(clipboard.files ?? []);
    if (files.length > 0) {
      event.preventDefault();
      const images = files.filter((file) => file.type.startsWith("image/"));
      const other = files.filter((file) => !file.type.startsWith("image/"));
      for (const image of images) await addInlineImage(image);
      if (other.length > 0) await addFiles(other);
      return;
    }
    const html = clipboard.getData("text/html");
    if (html) {
      event.preventDefault();
      try {
        const local = await captureLocalImages(html);
        insertHtml(captureImages(sanitizeComposeHtml(local)));
      } catch (caught) {
        error = errorMessage(caught);
      }
    }
  }

  // Native file drops arrive as HTML5 drag events because the compose window
  // disables Tauri's drag-drop bridge. WebKit often hands over only a
  // `file://` URI list with no File objects, so paths are read back through
  // Rust when that happens.
  function dragTypes(event: DragEvent): string[] {
    return event.dataTransfer ? Array.from(event.dataTransfer.types) : [];
  }

  function dragFiles(event: DragEvent): File[] {
    return Array.from(event.dataTransfer?.files ?? []);
  }

  function isExternalDrag(event: DragEvent): boolean {
    const types = dragTypes(event);
    return (
      dragFiles(event).length > 0 ||
      types.includes("Files") ||
      types.includes("text/uri-list")
    );
  }

  function droppedPaths(event: DragEvent): string[] {
    const list = event.dataTransfer?.getData("text/uri-list") ?? "";
    return list
      .split(/\r?\n/)
      .map((line) => line.trim())
      .filter((line) => line.toLowerCase().startsWith("file://"))
      .map((line) => {
        try {
          const url = new URL(line);
          const path = decodeURIComponent(url.pathname);
          // file:///C:/Users/me/a.pdf arrives as /C:/Users/me/a.pdf.
          return /^\/[A-Za-z]:\//.test(path) ? path.slice(1) : path;
        } catch {
          return "";
        }
      })
      .filter((path) => path.length > 0);
  }

  function onDragEnter(event: DragEvent) {
    if (!isExternalDrag(event)) return;
    event.preventDefault();
    dragDepth += 1;
    dropping = true;
  }

  function onDragOver(event: DragEvent) {
    if (!isExternalDrag(event)) return;
    event.preventDefault();
    if (event.dataTransfer) event.dataTransfer.dropEffect = "copy";
  }

  function onDragLeave(event: DragEvent) {
    if (!isExternalDrag(event)) return;
    dragDepth = Math.max(0, dragDepth - 1);
    if (dragDepth === 0) dropping = false;
  }

  async function onDrop(event: DragEvent) {
    if (nativeDrop) return;
    const files = dragFiles(event);
    const paths = files.length > 0 ? [] : droppedPaths(event);
    dragDepth = 0;
    dropping = false;
    // A dropped link or text carries neither files nor paths: let the editor
    // handle it as usual.
    if (files.length === 0 && paths.length === 0) return;
    event.preventDefault();
    if (files.length > 0) {
      await addFiles(files);
      return;
    }
    try {
      addUploads(await api.readAttachmentPaths(paths));
    } catch (caught) {
      error = errorMessage(caught);
    }
  }

  function removeAttachment(index: number) {
    attachments = attachments.filter((_, position) => position !== index);
    markDirty();
  }

  function removeCarried(index: number) {
    const removed = carried[index];
    if (!removed) return;
    carried = carried.filter((_, position) => position !== index);
    forwardExcluded = [...forwardExcluded, removed.id];
    markDirty();
  }

  async function saveDraft(): Promise<boolean> {
    if (saving || sending) return false;
    if (!accountId) {
      error = "Choose an account before saving.";
      return false;
    }
    saving = true;
    const savedAtChange = changeCount;
    try {
      const saved = await api.saveDraft(payload(false), draftId ?? undefined);
      draftId = saved.id;
      if (changeCount === savedAtChange) dirty = false;
      error = null;
      return true;
    } catch (caught) {
      error = errorMessage(caught);
      return false;
    } finally {
      saving = false;
      if (closePending) {
        closePending = false;
        void close();
      }
    }
  }

  async function send() {
    if (sending) return;
    error = null;
    if (!accountId) {
      error = "Choose an account before sending.";
      return;
    }
    const recipientIssue = recipientProblem(to, cc);
    if (recipientIssue) {
      error = recipientIssue;
      return;
    }
    if (totalBytes > MAX_BYTES) {
      error = "Attachments exceed the 25 MB limit.";
      return;
    }
    sending = true;
    try {
      await api.sendMessage(payload(true), draftId ?? undefined);
      onSent(accountId);
    } catch (caught) {
      error = errorMessage(caught);
    } finally {
      sending = false;
    }
  }

  function hasContent(): boolean {
    return Boolean(
      to.trim() ||
        cc.trim() ||
        subject.trim() ||
        editorText().trim() ||
        attachments.length > 0 ||
        inlineImages.length > 0 ||
        carried.length > 0
    );
  }

  async function close() {
    if (sending) return;
    if (saving) {
      closePending = true;
      return;
    }
    const needsSave = dirty && (draftId !== null || hasContent());
    if (needsSave && accountId && !(await saveDraft())) return;
    onClose();
  }

  export function requestClose(): void {
    void close();
  }

  async function runAi(
    aiMode: "fix" | "generate",
    instruction = aiInstruction.trim()
  ) {
    if (aiBusy) return;
    aiBusy = true;
    aiError = null;
    aiPreview = "";
    try {
      const signature = currentSignature();
      const response = await api.aiCompose(
        {
          mode: aiMode,
          instruction,
          text: textWithoutSignature(),
          subject
        },
        undefined,
        (delta) => {
          if (delta.path === "text") aiPreview += delta.text;
        }
      );
      if (aiMode === "fix") {
        bodyHtml = appendSignature(textToHtml(response.text), signature);
        if (bodyInput) bodyInput.innerHTML = bodyHtml;
        syncBody();
        aiOpen = false;
      } else {
        insertHtml(textToHtml(response.text));
        aiInstruction = "";
        aiOpen = false;
      }
    } catch (caught) {
      const message = errorMessage(caught);
      if (aiMode === "fix") {
        aiOpen = false;
        error = message;
      } else {
        aiError = message;
      }
    } finally {
      aiBusy = false;
      aiPreview = "";
    }
  }

  function selectContact(contact: Contact) {
    to = replaceRecipientToken(to, contact);
    suggestOpen = false;
    markDirty();
    requestAnimationFrame(() => toInput?.focus());
  }

  function onToKeydown(event: KeyboardEvent) {
    if (!suggestOpen || visibleSuggestions.length === 0) return;
    if (event.key === "ArrowDown") {
      event.preventDefault();
      suggestIndex = (suggestIndex + 1) % visibleSuggestions.length;
    } else if (event.key === "ArrowUp") {
      event.preventDefault();
      suggestIndex =
        (suggestIndex - 1 + visibleSuggestions.length) % visibleSuggestions.length;
    } else if (event.key === "Enter" || event.key === "Tab") {
      event.preventDefault();
      selectContact(visibleSuggestions[suggestIndex] ?? visibleSuggestions[0]);
    } else if (event.key === "Escape") {
      event.preventDefault();
      suggestOpen = false;
    }
  }

  async function loadSuggestions(value: string) {
    const query = recipientToken(value);
    clearTimeout(contactTimer);
    if (!query) {
      suggestions = [];
      return;
    }
    const request = ++contactRequest;
    contactTimer = setTimeout(() => {
      void api
        .listContacts(
          accounts.find((candidate) => candidate.id === accountId)?.space_id ?? 0,
          query,
          8
        )
        .then((result) => {
          if (request === contactRequest) suggestions = result;
        })
        .catch(() => {
          if (request === contactRequest) suggestions = [];
        });
    }, 120);
  }

  function onToInput(value: string) {
    to = value;
    suggestIndex = 0;
    suggestOpen = recipientToken(value).length > 0;
    void loadSuggestions(value);
    markDirty();
  }

  function focusBodyStart() {
    if (!bodyInput) return;
    bodyInput.focus();
    const selection = window.getSelection();
    if (!selection) return;
    const range = document.createRange();
    const firstBlock = bodyInput.querySelector("[data-auramail-body]");
    if (firstBlock) {
      range.setStart(firstBlock, 0);
    } else {
      range.selectNodeContents(bodyInput);
    }
    range.collapse(true);
    selection.removeAllRanges();
    selection.addRange(range);
  }

  onMount(() => {
    if (bodyInput) bodyInput.innerHTML = bodyHtml;
    if (composeFocusTarget(mode) === "body") {
      focusBodyStart();
    } else {
      toInput?.focus();
    }
    const timer = setInterval(() => {
      if (dirty && accountId && (draftId !== null || hasContent()) && !saving && !sending && !aiBusy) {
        void saveDraft();
      }
    }, 5000);
    let stopDragDrop: (() => void) | undefined;
    if (typeof window !== "undefined" && "__TAURI_INTERNALS__" in window) {
      // The compose window keeps Tauri's native drop handler, so the OS hands
      // us real file paths instead of letting the webview open the file.
      void getCurrentWebview()
        .onDragDropEvent((event) => {
          const payload = event.payload;
          if (payload.type === "enter" || payload.type === "over") {
            dropping = true;
            return;
          }
          if (payload.type === "leave") {
            dropping = false;
            return;
          }
          dropping = false;
          if (payload.paths.length === 0) return;
          void (async () => {
            try {
              addUploads(await api.readAttachmentPaths(payload.paths));
            } catch (caught) {
              error = errorMessage(caught);
            }
          })();
        })
        .then((stop) => {
          stopDragDrop = stop;
          nativeDrop = true;
        });
    }
    return () => {
      clearInterval(timer);
      clearTimeout(contactTimer);
      stopDragDrop?.();
    };
  });
</script>

<svelte:window
  onpointerdown={(event) => {
    if (!linkOpen) return;
    const target = event.target as Element | null;
    if (
      !target?.closest(".link-popover") &&
      !target?.closest(".toolbar-link")
    ) {
      closeLinkPopover();
    }
  }}
  onkeydown={(event) => {
    if (event.key === "Escape" && linkOpen) {
      event.preventDefault();
      closeLinkPopover();
    }
  }}
/>

<section
  class="composer"
  class:dropping
  aria-label="Compose message"
  ondragenter={onDragEnter}
  ondragover={onDragOver}
  ondragleave={onDragLeave}
  ondrop={(event) => void onDrop(event)}
>
  <header class="composer-head">
    <h2>{title}</h2>
    <div class="account-picker">
      <span class="account-label">From</span>
      <button
        class="account-trigger"
        type="button"
        aria-haspopup="listbox"
        aria-expanded={fromOpen}
        onclick={() => (fromOpen = !fromOpen)}
      >
        <span>{currentAccount?.email ?? "Select account"}</span>
        <ChevronDown size={14} />
      </button>
      {#if fromOpen}
        <button
          class="menu-backdrop"
          type="button"
          aria-label="Close account menu"
          onclick={() => (fromOpen = false)}
        ></button>
        <div class="account-menu" role="listbox" aria-label="Sending account">
          {#each accounts as account (account.id)}
            <button
              type="button"
              class:active={account.id === accountId}
              role="option"
              aria-selected={account.id === accountId}
              onclick={() => {
                accountId = account.id;
                fromOpen = false;
                updateSignature(account.id);
                markDirty();
              }}
            >
              <span>{account.email}</span>
              {#if account.id === accountId}<Check size={14} />{/if}
            </button>
          {/each}
        </div>
      {/if}
    </div>
    <button
      class="icon-btn"
      type="button"
      aria-label="Close composer"
      title="Close"
      disabled={sending}
      onclick={() => void close()}
    >
      <X size={17} />
    </button>
  </header>

  <div class="fields">
    <label class="field to-field">
      <span>To</span>
      <div class="to-wrap">
        <input
          bind:this={toInput}
          value={to}
          autocomplete="off"
          aria-autocomplete="list"
          oninput={(event) => onToInput(event.currentTarget.value)}
          onkeydown={onToKeydown}
          onfocus={() => {
            if (recipientToken(to)) {
              suggestOpen = true;
              void loadSuggestions(to);
            }
          }}
          onblur={() => setTimeout(() => (suggestOpen = false), 150)}
        />
        {#if visibleSuggestions.length > 0}
          <div class="suggestions" role="listbox" aria-label="Recipient suggestions">
            {#each visibleSuggestions as contact, index (contact.email)}
              <button
                type="button"
                class:active={index === suggestIndex}
                role="option"
                aria-selected={index === suggestIndex}
                onmousedown={preventToolbarBlur}
                onclick={() => selectContact(contact)}
              >
                <span class="suggestion-name">{contact.name || contact.email}</span>
                {#if contact.name}<span class="suggestion-email">{contact.email}</span>{/if}
              </button>
            {/each}
          </div>
        {/if}
      </div>
    </label>
    <label class="field">
      <span>Cc</span>
      <input
        value={cc}
        placeholder="Optional"
        oninput={(event) => {
          cc = event.currentTarget.value;
          markDirty();
        }}
      />
    </label>
    <label class="field subject">
      <span>Subject</span>
      <input
        value={subject}
        placeholder="Subject"
        oninput={(event) => {
          subject = event.currentTarget.value;
          markDirty();
        }}
      />
    </label>
  </div>

  <div class="editor-shell">
    <div class="toolbar" role="toolbar" aria-label="Formatting">
      <button type="button" title="Bold" aria-label="Bold" onmousedown={preventToolbarBlur} onclick={() => format("bold")}>
        <Bold size={15} />
      </button>
      <button type="button" title="Italic" aria-label="Italic" onmousedown={preventToolbarBlur} onclick={() => format("italic")}>
        <Italic size={15} />
      </button>
      <button type="button" title="Underline" aria-label="Underline" onmousedown={preventToolbarBlur} onclick={() => format("underline")}>
        <Underline size={15} />
      </button>
      <span class="toolbar-sep"></span>
      <button type="button" title="Bulleted list" aria-label="Bulleted list" onmousedown={preventToolbarBlur} onclick={() => format("insertUnorderedList")}>
        <List size={15} />
      </button>
      <button type="button" title="Numbered list" aria-label="Numbered list" onmousedown={preventToolbarBlur} onclick={() => format("insertOrderedList")}>
        <ListOrdered size={15} />
      </button>
      <button
        class="toolbar-link"
        type="button"
        title="Link"
        aria-label="Insert link"
        aria-haspopup="dialog"
        aria-expanded={linkOpen}
        onmousedown={preventToolbarBlur}
        onclick={openLinkPopover}
      >
        <Link2 size={15} />
      </button>
      <button type="button" title="Insert image" aria-label="Insert image" onmousedown={preventToolbarBlur} onclick={() => imageInput?.click()}>
        <ImagePlus size={15} />
      </button>
      <div class="color-picker">
        <button
          type="button"
          title="Text color"
          aria-label="Text color"
          aria-expanded={colorOpen}
          onmousedown={preventToolbarBlur}
          onclick={() => (colorOpen = !colorOpen)}
        >
          <Palette size={15} />
        </button>
        {#if colorOpen}
          <div class="color-menu">
            {#each COLORS as color (color)}
              <button
                type="button"
                class="swatch"
                style:background={color}
                aria-label={`Text color ${color}`}
                onmousedown={preventToolbarBlur}
                onclick={() => {
                  format("foreColor", color);
                  colorOpen = false;
                }}
              ></button>
            {/each}
          </div>
        {/if}
      </div>
      <button type="button" title="Add signature" aria-label="Add signature" onmousedown={preventToolbarBlur} onclick={() => updateSignature(accountId, true)}>
        <PenLine size={15} />
      </button>
      <button type="button" title="Clear formatting" aria-label="Clear formatting" onmousedown={preventToolbarBlur} onclick={() => format("removeFormat")}>
        <RemoveFormatting size={15} />
      </button>
      <span class="toolbar-spacer"></span>
      <button
        class="toolbar-ai ai-draft"
        class:active={aiOpen}
        type="button"
        title="AI Draft"
        aria-label="AI Draft"
        aria-haspopup="dialog"
        aria-expanded={aiOpen}
        disabled={aiBusy}
        onmousedown={preventToolbarBlur}
        onclick={() => {
          captureSelection();
          aiOpen = !aiOpen;
          aiError = null;
        }}
      >
        <BrainCircuit size={15} />
      </button>
      <button
        class="toolbar-ai fix"
        type="button"
        title="Fix grammar, spelling, and wording"
        aria-label="Fix grammar, spelling, and wording"
        disabled={aiBusy || !body.trim()}
        onclick={() => {
          aiOpen = false;
          void runAi("fix", "");
        }}
      >
        <WandSparkles size={15} />
      </button>
    </div>

    <div
      bind:this={bodyInput}
      class="body"
      contenteditable="true"
      role="textbox"
      tabindex="0"
      aria-multiline="true"
      aria-label="Message body"
      data-placeholder="Write a message…"
      oninput={syncBody}
      onpaste={(event) => void onPaste(event)}
      onkeyup={captureSelection}
      onmouseup={captureSelection}
    ></div>
    {#if aiOpen}
      <div class="ai-popover" role="dialog" aria-label="AI Draft">
        <textarea
          bind:value={aiInstruction}
          placeholder="Describe what to write…"
          rows="3"
          onkeydown={(event) => {
            if (event.key === "Enter" && !event.shiftKey) {
              event.preventDefault();
              if (aiInstruction.trim()) void runAi("generate");
            }
          }}
        ></textarea>
        {#if aiBusy && aiPreview}
          <p class="ai-preview" aria-live="polite">{aiPreview}</p>
        {/if}
        {#if aiError}<p class="ai-error" role="alert">{aiError}</p>{/if}
      </div>
    {/if}
    {#if aiBusy && aiPreview && !aiOpen}
      <div class="ai-popover ai-stream-popover" role="status" aria-live="polite">
        <p class="ai-preview">{aiPreview}</p>
      </div>
    {/if}
    {#if linkOpen && linkPosition}
      <div
        class="link-popover"
        role="dialog"
        aria-label="Insert link"
        style:left={`${linkPosition.left}px`}
        style:top={`${linkPosition.top}px`}
      >
        <form
          class="link-form"
          onsubmit={(event) => {
            event.preventDefault();
            applyLink();
          }}
        >
          <label>
            Link URL
            <input
              bind:this={linkInput}
              bind:value={linkUrl}
              placeholder="https://example.com"
              autocomplete="off"
              aria-label="Link URL"
              onkeydown={(event) => {
                if (event.key === "Escape") {
                  event.preventDefault();
                  closeLinkPopover();
                }
              }}
            />
          </label>
          {#if linkError}<p class="link-error" role="alert">{linkError}</p>{/if}
          <div class="link-actions">
            <button type="button" onclick={closeLinkPopover}>Cancel</button>
            <button class="primary" type="submit">Add link</button>
          </div>
        </form>
      </div>
    {/if}
  </div>

  <div class="attachments">
    {#each attachments as attachment, index (index)}
      <span class="chip">
        <AttachmentIcon
          filename={attachment.name}
          mimeType={attachment.mimeType}
          size={13}
        />
        <span class="chip-name">{attachment.name}</span>
        <span class="chip-size">{formatBytes(base64ByteLength(attachment.data))}</span>
        <button
          type="button"
          class="chip-remove"
          aria-label={`Remove ${attachment.name}`}
          title="Remove attachment"
          onclick={() => removeAttachment(index)}
        >
          <X size={12} />
        </button>
      </span>
    {/each}
    {#each carried as attachment, index (attachment.id)}
      <span class="chip">
        <AttachmentIcon
          filename={attachment.filename}
          mimeType={attachment.mime_type}
          size={13}
        />
        <span class="chip-name">{attachment.filename}</span>
        <span class="chip-size">{formatBytes(attachment.size)}</span>
        <button
          type="button"
          class="chip-remove"
          aria-label={`Remove ${attachment.filename}`}
          title="Remove attachment"
          onclick={() => removeCarried(index)}
        >
          <X size={12} />
        </button>
      </span>
    {/each}
    {#if totalBytes > 0}
      <span class="total">{formatBytes(totalBytes)} of 25 MB</span>
    {/if}
  </div>

  {#if error}
    <p class="error" role="alert">{error}</p>
  {/if}

  <footer class="composer-foot">
    <input
      bind:this={fileInput}
      class="file-input"
      type="file"
      multiple
      aria-label="Attach files"
      onchange={(event) => void onFileChange(event)}
    />
    <input
      bind:this={imageInput}
      class="file-input"
      type="file"
      accept="image/*"
      multiple
      aria-label="Insert images"
      onchange={(event) => void onImageChange(event)}
    />
    <button class="send" type="button" disabled={sending || saving} onclick={() => void send()}>
      <Send size={15} />
      {sending ? "Sending…" : "Send"}
    </button>
    <button
      class="icon-action"
      type="button"
      aria-label="Attach files"
      title="Attach files"
      onclick={() => fileInput?.click()}
    >
      <Paperclip size={16} />
    </button>
  </footer>
  {#if dropping}
    <div class="drop-hint" aria-hidden="true">
      <Paperclip size={18} />
      <span>Drop files to attach</span>
    </div>
  {/if}
</section>

<style>
  .composer {
    position: relative;
    display: flex;
    flex-direction: column;
    width: 100%;
    height: 100%;
    min-width: 0;
    background: var(--bg);
  }
  .drop-hint {
    position: absolute;
    inset: 10px;
    z-index: 30;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    border: 1.5px dashed color-mix(in srgb, var(--accent) 60%, transparent);
    border-radius: 12px;
    background: color-mix(in srgb, var(--bg) 84%, transparent);
    color: var(--accent);
    font-size: 12.5px;
    font-weight: 550;
    pointer-events: none;
  }
  .composer-head {
    display: flex;
    align-items: center;
    gap: 10px;
    flex: none;
    padding: 12px 16px;
    background: var(--bg-raised);
    border-bottom: 1px solid color-mix(in srgb, var(--border) 55%, transparent);
  }
  h2 {
    flex: 1;
    margin: 0;
    color: var(--text-strong);
    font-size: 14px;
    font-weight: 650;
  }
  .account-picker {
    position: relative;
    display: flex;
    align-items: center;
    gap: 6px;
    color: var(--muted);
    font-size: 11px;
  }
  .account-label {
    font-weight: 600;
  }
  .account-trigger {
    display: flex;
    align-items: center;
    gap: 7px;
    max-width: 250px;
    height: 30px;
    padding: 0 9px;
    border: 1px solid color-mix(in srgb, var(--border) 65%, transparent);
    border-radius: 7px;
    background: var(--bg-raised);
    color: var(--text);
    font-size: 11.5px;
  }
  .account-trigger > span {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .account-trigger :global(svg) {
    color: var(--muted);
  }
  .menu-backdrop {
    position: fixed;
    inset: 0;
    z-index: 1;
    background: transparent;
  }
  .account-menu {
    position: absolute;
    top: calc(100% + 5px);
    right: 0;
    z-index: 2;
    min-width: 230px;
    padding: 4px;
    border: 1px solid color-mix(in srgb, var(--border) 65%, transparent);
    border-radius: 9px;
    background: var(--bg-raised);
    box-shadow: 0 14px 34px color-mix(in srgb, #000 24%, transparent);
  }
  .account-menu button {
    display: flex;
    align-items: center;
    gap: 8px;
    width: 100%;
    min-height: 32px;
    padding: 0 8px;
    border-radius: 6px;
    color: var(--text);
    text-align: left;
    font-size: 12px;
  }
  .account-menu button:hover,
  .account-menu button.active {
    background: var(--bg-hover);
  }
  .account-menu button > span {
    flex: 1;
    min-width: 0;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .icon-btn {
    display: grid;
    place-items: center;
    width: 28px;
    height: 28px;
    flex: none;
    border-radius: 7px;
    color: var(--muted);
  }
  .icon-btn:hover {
    color: var(--text);
    background: var(--bg-hover);
  }
  .fields {
    flex: none;
    padding: 10px 16px 4px;
  }
  .field {
    display: flex;
    align-items: center;
    gap: 8px;
    min-width: 0;
    padding: 5px 0;
    border-bottom: 1px solid color-mix(in srgb, var(--border) 40%, transparent);
  }
  .field > span {
    width: 46px;
    flex: none;
    color: var(--muted);
    font-size: 11px;
    font-weight: 600;
  }
  .field input {
    flex: 1;
    min-width: 0;
    height: 28px;
    border: 0;
    outline: 0;
    background: none;
    color: var(--text);
    font-size: 12.5px;
  }
  .to-wrap {
    position: relative;
    flex: 1;
    min-width: 0;
  }
  .to-wrap input {
    width: 100%;
  }
  .suggestions {
    position: absolute;
    top: calc(100% + 5px);
    left: 0;
    right: 0;
    z-index: 5;
    max-height: 230px;
    overflow-y: auto;
    padding: 4px;
    border: 1px solid color-mix(in srgb, var(--border) 65%, transparent);
    border-radius: 9px;
    background: var(--bg-raised);
    box-shadow: 0 14px 34px color-mix(in srgb, #000 24%, transparent);
  }
  .suggestions button {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    width: 100%;
    padding: 6px 8px;
    border-radius: 6px;
    text-align: left;
  }
  .suggestions button:hover,
  .suggestions button.active {
    background: var(--bg-hover);
  }
  .suggestion-name {
    color: var(--text);
    font-size: 12px;
  }
  .suggestion-email {
    color: var(--muted);
    font-size: 10.5px;
  }
  .editor-shell {
    position: relative;
    display: flex;
    flex: 1;
    flex-direction: column;
    min-height: 0;
    margin: 6px 16px 0;
    border: 1px solid color-mix(in srgb, var(--border) 55%, transparent);
    border-radius: 9px;
    background: var(--bg-raised);
    overflow: visible;
  }
  .editor-shell:focus-within {
    border-color: var(--accent);
  }
  .toolbar {
    display: flex;
    align-items: center;
    gap: 2px;
    flex: none;
    padding: 5px 6px;
    border-bottom: 1px solid color-mix(in srgb, var(--border) 45%, transparent);
  }
  .toolbar button {
    display: grid;
    place-items: center;
    width: 28px;
    height: 28px;
    border-radius: 6px;
    color: var(--muted);
  }
  .toolbar button:hover:not(:disabled) {
    color: var(--text);
    background: var(--bg-hover);
  }
  .toolbar-sep {
    width: 1px;
    height: 18px;
    margin: 0 3px;
    background: color-mix(in srgb, var(--border) 65%, transparent);
  }
  .toolbar-spacer {
    flex: 1;
  }
  .toolbar-ai.ai-draft {
    color: var(--accent);
    background: color-mix(in srgb, var(--accent) 12%, transparent);
  }
  .toolbar-ai.ai-draft:hover:not(:disabled),
  .toolbar-ai.ai-draft.active {
    background: color-mix(in srgb, var(--accent) 24%, transparent);
  }
  .toolbar-ai.fix {
    color: var(--text);
  }
  .toolbar-ai:disabled {
    color: var(--muted);
    background: transparent;
    cursor: default;
    opacity: 0.35;
  }
  .color-picker {
    position: relative;
  }
  .color-menu {
    position: absolute;
    top: calc(100% + 5px);
    left: 0;
    z-index: 4;
    display: flex;
    gap: 5px;
    padding: 6px;
    border: 1px solid color-mix(in srgb, var(--border) 65%, transparent);
    border-radius: 9px;
    background: var(--bg-raised);
    box-shadow: 0 12px 28px color-mix(in srgb, #000 22%, transparent);
  }
  .swatch {
    width: 20px !important;
    height: 20px !important;
    border: 1px solid color-mix(in srgb, var(--border) 60%, transparent) !important;
    border-radius: 50% !important;
  }
  .ai-popover {
    position: absolute;
    top: 39px;
    right: 6px;
    z-index: 10;
    width: min(360px, calc(100% - 12px));
    padding: 10px;
    border: 1px solid color-mix(in srgb, var(--border) 65%, transparent);
    border-radius: 10px;
    background: var(--bg-raised);
    box-shadow: 0 16px 40px color-mix(in srgb, #000 26%, transparent);
  }
  .ai-preview {
    max-height: 140px;
    margin: 8px 0 0;
    padding: 8px 9px;
    overflow-y: auto;
    border: 1px solid color-mix(in srgb, var(--border) 45%, transparent);
    border-radius: 8px;
    background: color-mix(in srgb, var(--bg) 55%, transparent);
    color: var(--text-muted);
    font-size: 13px;
    line-height: 1.45;
    white-space: pre-wrap;
  }

  .ai-popover textarea {
    width: 100%;
    min-height: 62px;
    margin-top: 8px;
    padding: 8px 9px;
    border: 1px solid color-mix(in srgb, var(--border) 60%, transparent);
    border-radius: 7px;
    outline: 0;
    background: var(--bg);
    color: var(--text);
    font-family: inherit;
    font-size: 12px;
    line-height: 1.45;
    resize: vertical;
  }
  .ai-popover textarea:focus {
    border-color: var(--accent);
  }
  .ai-error {
    margin: 8px 0 0;
    color: var(--danger, #e5484d);
    font-size: 11.5px;
  }
  .link-popover {
    position: fixed;
    z-index: 30;
    width: min(330px, calc(100vw - 20px));
    padding: 12px;
    border: 1px solid color-mix(in srgb, var(--border) 70%, transparent);
    border-radius: 10px;
    background: var(--bg-raised);
    box-shadow: 0 16px 40px color-mix(in srgb, #000 28%, transparent);
  }
  .link-form {
    display: flex;
    flex-direction: column;
    gap: 9px;
  }
  .link-popover label {
    display: flex;
    flex-direction: column;
    gap: 5px;
    color: var(--muted);
    font-size: 10.5px;
    font-weight: 550;
  }
  .link-popover input {
    width: 100%;
    height: 32px;
    padding: 0 9px;
    border: 1px solid color-mix(in srgb, var(--border) 70%, transparent);
    border-radius: 7px;
    outline: 0;
    background: var(--bg);
    color: var(--text);
    font: inherit;
    font-size: 12px;
  }
  .link-popover input:focus {
    border-color: var(--accent);
    box-shadow: 0 0 0 2px color-mix(in srgb, var(--accent) 16%, transparent);
  }
  .link-actions {
    display: flex;
    justify-content: flex-end;
    gap: 6px;
  }
  .link-actions button {
    height: 30px;
    padding: 0 11px;
    border: 1px solid color-mix(in srgb, var(--border) 65%, transparent);
    border-radius: 7px;
    background: transparent;
    color: var(--text);
    font-size: 11px;
    font-weight: 600;
  }
  .link-actions button:hover {
    background: var(--bg-hover);
  }
  .link-actions .primary {
    border-color: var(--accent);
    background: var(--accent);
    color: var(--bg);
  }
  .link-actions .primary:hover {
    filter: brightness(1.06);
  }
  .link-error {
    margin: 0;
    color: var(--danger, #e5484d);
    font-size: 10.5px;
  }
  .body {
    flex: 1;
    min-height: 180px;
    padding: 11px 12px;
    border: 0;
    outline: 0;
    overflow-y: auto;
    color: var(--text);
    font-size: 13px;
    line-height: 1.6;
    overflow-wrap: anywhere;
  }
  .editor-shell .body:focus-visible {
    outline: none;
    box-shadow: none;
  }
  .body:empty::before {
    content: attr(data-placeholder);
    color: var(--muted);
    pointer-events: none;
  }
  .body :global(img) {
    max-width: 100%;
    height: auto;
  }
  .body :global(a) {
    color: var(--accent);
  }
  .body :global([data-auramail-body]) {
    min-height: 1.6em;
    outline: 0;
  }
  .body :global([data-auramail-signature]) {
    margin: 0;
    padding: 0;
    background: transparent;
  }
  :global(html[data-theme-dark="true"]) .body
    :global([data-auramail-signature] *:not(img):not(svg):not(svg *)),
  :global(html[data-theme-dark="true"]) .body :global([data-auramail-signature]) {
    background-color: transparent !important;
    color: var(--text) !important;
  }
  /* Logos are usually dark artwork on transparency. Keep a light backing so
     they remain visible when the composer is dark. */
  :global(html[data-theme-dark="true"]) .body
    :global([data-auramail-signature] img:not([width="24"][height="24"])) {
    background-color: #fff !important;
    color: initial !important;
  }
  :global(html[data-theme-dark="true"]) .body :global([data-auramail-signature] a) {
    color: var(--accent) !important;
  }
  .attachments {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 7px;
    flex: none;
    padding: 10px 16px 0;
  }
  .chip {
    display: flex;
    align-items: center;
    gap: 6px;
    max-width: 100%;
    padding: 4px 8px;
    border: 1px solid color-mix(in srgb, var(--border) 65%, transparent);
    border-radius: 8px;
    background: var(--bg-raised);
    color: var(--text);
    font-size: 11px;
  }
  .chip-name {
    overflow: hidden;
    max-width: 220px;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .chip-size,
  .total {
    color: var(--muted);
    font-size: 10.5px;
  }
  .chip-remove {
    display: grid;
    place-items: center;
    width: 18px;
    height: 18px;
    border-radius: 5px;
    color: var(--muted);
  }
  .chip-remove:hover {
    color: var(--danger, #e5484d);
    background: var(--bg-hover);
  }
  .error {
    flex: none;
    margin: 10px 16px 0;
    padding: 8px 10px;
    border-radius: 8px;
    background: color-mix(in srgb, var(--danger, #e5484d) 12%, transparent);
    color: var(--danger, #e5484d);
    font-size: 12px;
    overflow-wrap: anywhere;
  }
  .composer-foot {
    position: relative;
    display: flex;
    align-items: center;
    gap: 7px;
    flex: none;
    padding: 12px 16px;
  }
  .file-input {
    display: none;
  }
  .send {
    display: flex;
    align-items: center;
    gap: 6px;
    height: 32px;
    padding: 0 11px;
    border-radius: 8px;
    font-size: 12px;
    font-weight: 600;
    background: var(--accent);
    color: var(--bg);
  }
  .send:hover:not(:disabled) {
    filter: brightness(1.06);
  }
  .icon-action {
    display: grid;
    place-items: center;
    width: 32px;
    height: 32px;
    flex: none;
    border: 1px solid color-mix(in srgb, var(--border) 60%, transparent);
    border-radius: 8px;
    color: var(--text);
  }
  .icon-action:hover {
    background: var(--bg-hover);
  }
  .send:disabled,
  .icon-action:disabled {
    cursor: default;
    opacity: 0.5;
  }
  @media (max-width: 620px) {
    .account-label {
      display: none;
    }
    .account-trigger {
      max-width: 150px;
    }
  }
</style>
