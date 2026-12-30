<script lang="ts">
  import { Button } from "@ui-sdk/svelte/button";
  import {
    AlertDialog,
    AlertDialogBackdrop,
    AlertDialogClose,
    AlertDialogContent,
    AlertDialogDescription,
    AlertDialogTitle,
  } from "@ui-sdk/svelte/alert-dialog";

  interface Props {
    open?: boolean;
    title: string;
    description: string;
    confirmLabel?: string;
    cancelLabel?: string;
    busyLabel?: string;
    destructive?: boolean;
    onconfirm: () => void | Promise<void>;
    onclose?: () => void;
  }

  let {
    open = $bindable(true),
    title,
    description,
    confirmLabel = "Confirm",
    cancelLabel = "Cancel",
    busyLabel,
    destructive = true,
    onconfirm,
    onclose,
  }: Props = $props();

  let busy = $state(false);
  let error = $state<string | null>(null);

  function close() {
    error = null;
    if (onclose) onclose();
    else open = false;
  }

  async function confirm() {
    if (busy) return;
    busy = true;
    error = null;
    try {
      await onconfirm();
      close();
    } catch (failure) {
      error = failure instanceof Error ? failure.message : "Could not complete this action.";
    } finally {
      busy = false;
    }
  }
</script>

<AlertDialog
  {open}
  dismissible={!busy}
  onOpenChange={(next, details) => {
    if (next) {
      open = true;
      return;
    }
    details.cancel();
    if (!busy) close();
  }}
>
  <AlertDialogBackdrop />
  <AlertDialogContent class="ds-confirm-dialog">
    <div data-slot="stack">
      <AlertDialogTitle>{title}</AlertDialogTitle>
      <AlertDialogDescription>{description}</AlertDialogDescription>
    </div>
    {#if error}
      <p class="ds-confirm-error" role="alert">{error}</p>
    {/if}
    <div data-slot="row">
      <AlertDialogClose disabled={busy}>{cancelLabel}</AlertDialogClose>
      <Button
        data-variant={destructive ? "destructive" : "solid"}
        disabled={busy}
        onclick={() => void confirm()}
      >
        {busy && busyLabel ? busyLabel : confirmLabel}
      </Button>
    </div>
  </AlertDialogContent>
</AlertDialog>
