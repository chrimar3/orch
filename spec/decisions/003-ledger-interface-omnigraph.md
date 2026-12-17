# 003 · Ledger ως interface, backend Omnigraph embedded

Ημερομηνία: 2026-10-20 · Έκδοση spec: v1.7 · Απόφαση: εγκρίθηκε

## Context
Το Omnigraph (ModernRelay, MIT) προσφέρει ουρά εργασιών για agents με atomic claims (cookbook beads), branches με merge και Cedar policies. Δεν έχει router, scheduler, quota ή έννοια vendor — καλύπτει μόνο την αποθήκευση του orch. Χωρίς server είναι ένας writer τη φορά.

## Απόφαση
- Ο orch μένει custom (intake, classifier, planner, router, dispatcher, gates, scheduler).
- Ο ledger γίνεται `Ledger` interface (`create_task`, `claim`, `close`, `append_event`, `query`) με backends `sqlite` (fallback) και `omnigraph` (embedded, file-backed). Ο μόνος writer είναι ο orch, άρα το embedded mode αρκεί.
- Spike 3 ωρών με το cookbook beads σε sandbox πριν την επιλογή backend. Περνά αν τρέχει το query «ποια tasks μπλοκάρουν τον G2» και το διπλό claim απορρίπτεται. Kill: version mismatch πάνω από μία ώρα.
- Το brain μένει markdown-canonical. Omnigraph ως index στο Κύμα 2 (trigger: server ή ≥3 agents ταυτόχρονα). Graph-canonical μόνο με trigger company brain πολλών πελατών της εταιρείας (Spec v2).
- Branches: git branch ανά agent run, PR = approval inbox, shadow = branch χωρίς merge. Graph branches όταν υπάρξει server.
- Κλείνει η ανοιχτή απόφαση «Obsidian ως viewer στο κινητό»: ναι, μέχρι το στάδιο 2.

## Γιατί όχι Omnigraph ως brain τώρα
Τα τρία πλεονεκτήματα (atomic claims, branches, policies) έχουν αξία μόνο με πολλούς ταυτόχρονους writers, δηλαδή με server. Χωρίς server πληρώνεις νέο format, νέα γλώσσα και καμία προβολή στο κινητό (το /mcp θέλει server) χωρίς το όφελος. Leverage ως brain χωρίς server: 1,24–1,86 ανάλογα με την ευκολία — κάτω από 2,0.

## Κόστος
Μία μέρα παραπάνω στο orch MVP για το interface. Spike 3 ώρες.

## Kill criterion
Αν σε 60 μέρες το backend Omnigraph δεν έχει δώσει ούτε ένα query που άλλαξε απόφαση, ο ledger μένει sqlite και το Omnigraph πάει στη λίστα παρακολούθησης.
