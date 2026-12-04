# CLI command reference

Every command and option, at man-page detail. The full per-command help is reproduced first, then the JSON output reference.

## Per-command help

```text
===== init =====
                                                                                
 Usage: use-or-lose init [OPTIONS]                                              
                                                                                
 Create with Manual Starting Balances or Carry Over From Previous Leave Year.   
                                                                                
 Default manual init never imports predecessor history and emits no generic     
 no-carryover warning. Both modes refuse an existing destination.               
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year                                   <int>    New leave year (create  │
│                                                      only).                  │
│                                                      [required]              │
│    --leave-year-start                       <str>    Manual start date;      │
│                                                      carryover derives the   │
│                                                      adjacent source end + 1 │
│                                                      day.                    │
│    --annual-accrual                         <float>  Manual annual accrual   │
│                                                      hours per period        │
│                                                      (default 6).            │
│    --annual-start                           <float>  Manual starting annual  │
│                                                      hours.                  │
│    --sick-start                             <float>  Manual starting sick    │
│                                                      hours.                  │
│    --comp-start                             <float>  Manual starting comp    │
│                                                      hours.                  │
│    --credit-start                           <float>  Manual starting credit  │
│                                                      hours.                  │
│    --travel-comp-start                      <float>  Manual starting travel  │
│                                                      comp hours.             │
│    --time-off-award-sta…                    <float>  Manual starting         │
│                                                      time-off award hours.   │
│    --religious-comp-sta…                    <float>  Manual starting         │
│                                                      religious comp hours.   │
│    --restored-annual-st…                    <float>  Manual starting         │
│                                                      restored annual hours.  │
│    --holiday-source                         <str>    Holiday source:         │
│                                                      python_holidays or      │
│                                                      opm_ics.                │
│                                                      [default:               │
│                                                      python_holidays]        │
│    --holiday-ics-url                        <str>    Holiday calendar URL.   │
│                                                      [default:               │
│                                                      https://www.opm.gov/po… │
│    --data-dir                               <path>   Data directory          │
│                                                      override.               │
│    --manual                 --no-manual              Independent manual      │
│                                                      baseline; this is the   │
│                                                      legacy default.         │
│                                                      [default: no-manual]    │
│    --from-year                              <int>    Explicit adjacent       │
│                                                      predecessor; mutually   │
│                                                      exclusive with manual   │
│                                                      balances.               │
│    --preview                --no-preview             Read-only creation      │
│                                                      preview; creates no     │
│                                                      directories or files.   │
│                                                      [default: no-preview]   │
│    --json                                            Machine-readable        │
│                                                      preview or creation     │
│                                                      result.                 │
│    --pay-periods                            <int>    Explicit agency         │
│                                                      schedule of 26 or 27    │
│                                                      pay periods.            │
│    --expected-fingerpri…                    <str>    Reject apply if the     │
│                                                      reviewed preview        │
│                                                      changed.                │
│    --help                                            Show this message and   │
│                                                      exit.                   │
╰──────────────────────────────────────────────────────────────────────────────╯

===== add =====
                                                                                
 Usage: use-or-lose add [OPTIONS]                                               
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│    --year                                       <int>    Leave year.         │
│ *  --date                                       <str>    Transaction date    │
│                                                          YYYY-MM-DD or       │
│                                                          today.              │
│                                                          [required]          │
│ *  --category                                   <str>    Leave category.     │
│                                                          [required]          │
│    --earned                                     <float>  Hours earned.       │
│    --used                                       <float>  Hours used.         │
│    --worked                                     <float>  Hours worked.       │
│    --adjusted                                   <float>  Hours adjusted.     │
│    --description                                <str>    Transaction         │
│                                                          description.        │
│    --status                                     <str>    Transaction status. │
│                                                          [default: planned]  │
│    --source                                     <str>    Transaction source. │
│                                                          [default: manual]   │
│    --authoritative       --no-authoritative              Remove existing     │
│                                                          same-date/category… │
│                                                          transactions before │
│                                                          adding this one.    │
│                                                          [default:           │
│                                                          no-authoritative]   │
│    --json                                                Emit                │
│                                                          machine-readable    │
│                                                          JSON.               │
│    --show-transactio…                                    Show transaction    │
│                                                          IDs in              │
│                                                          human-readable      │
│                                                          output.             │
│    --data-dir                                   <path>   Data directory      │
│                                                          override.           │
│    --acknowledge-fml…    --no-acknowledge-f…             Confirm same-day    │
│                                                          manual FMLA is      │
│                                                          additional non-PPL  │
│                                                          use.                │
│                                                          [default:           │
│                                                          no-acknowledge-fml… │
│    --help                                                Show this message   │
│                                                          and exit.           │
╰──────────────────────────────────────────────────────────────────────────────╯

===== set-day =====
                                                                                
 Usage: use-or-lose set-day [OPTIONS]                                           
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --date                                      <str>    Date to update       │
│                                                         YYYY-MM-DD or today. │
│                                                         [required]           │
│    --authoritative       --no-authoritative             Replace active       │
│                                                         transactions for     │
│                                                         supplied categories  │
│                                                         on this date.        │
│                                                         [default:            │
│                                                         no-authoritative]    │
│    --json                                               Emit                 │
│                                                         machine-readable     │
│                                                         JSON.                │
│    --annual                                    <float>  Signed annual leave  │
│                                                         hours.               │
│    --annual-comment                            <str>    Annual leave         │
│                                                         comment.             │
│    --sick                                      <float>  Signed sick leave    │
│                                                         hours.               │
│    --sick-comment                              <str>    Sick leave comment.  │
│    --credit                                    <float>  Signed credit hours. │
│    --credit-comment                            <str>    Credit hours         │
│                                                         comment.             │
│    --comp                                      <float>  Signed comp time     │
│                                                         hours.               │
│    --comp-comment                              <str>    Comp time comment.   │
│    --travel-comp                               <float>  Signed travel comp   │
│                                                         hours.               │
│    --travel-comp-com…                          <str>    Travel comp comment. │
│    --overtime                                  <float>  Signed overtime      │
│                                                         hours.               │
│    --overtime-comment                          <str>    Overtime comment.    │
│    --admin                                     <float>  Signed admin leave   │
│                                                         hours.               │
│    --admin-comment                             <str>    Admin leave comment. │
│    --lwop                                      <float>  Signed LWOP hours.   │
│    --lwop-comment                              <str>    LWOP comment.        │
│    --military                                  <float>  Signed military      │
│                                                         leave hours.         │
│    --military-comment                          <str>    Military leave       │
│                                                         comment.             │
│    --court                                     <float>  Signed court leave   │
│                                                         hours.               │
│    --court-comment                             <str>    Court leave comment. │
│    --religious-comp                            <float>  Signed religious     │
│                                                         comp hours.          │
│    --religious-comp-…                          <str>    Religious comp       │
│                                                         comment.             │
│    --time-off-award                            <float>  Signed time-off      │
│                                                         award hours.         │
│    --time-off-award-…                          <str>    Time-off award       │
│                                                         comment.             │
│    --excused                                   <float>  Signed excused leave │
│                                                         hours.               │
│    --excused-comment                           <str>    Excused leave        │
│                                                         comment.             │
│    --holiday                                   <float>  Signed holiday       │
│                                                         hours.               │
│    --holiday-comment                           <str>    Holiday comment.     │
│    --flex                                      <float>  Signed flex hours.   │
│    --flex-comment                              <str>    Flex comment.        │
│    --other                                     <float>  Signed other leave   │
│                                                         hours.               │
│    --other-comment                             <str>    Other leave comment. │
│    --restored-annual                           <float>  Signed restored      │
│                                                         annual leave hours.  │
│    --restored-annual…                          <str>    Restored annual      │
│                                                         leave comment.       │
│    --ppl                                       <float>  Paid Parental Leave: │
│                                                         positive dated       │
│                                                         entitlement,         │
│                                                         negative usage.      │
│    --ppl-comment                               <str>    Paid Parental Leave  │
│                                                         comment.             │
│    --fmla                                      <float>  FMLA usage only,     │
│                                                         entered as negative  │
│                                                         hours.               │
│    --fmla-comment                              <str>    FMLA tracker         │
│                                                         comment; PPL         │
│                                                         contributes          │
│                                                         automatically.       │
│    --data-dir                                  <path>   Data directory       │
│                                                         override.            │
│    --acknowledge-fml…    --no-acknowledge-…             Confirm same-day     │
│                                                         manual FMLA is       │
│                                                         additional non-PPL   │
│                                                         use.                 │
│                                                         [default:            │
│                                                         no-acknowledge-fmla… │
│    --help                                               Show this message    │
│                                                         and exit.            │
╰──────────────────────────────────────────────────────────────────────────────╯

===== accrual-change =====
                                                                                
 Usage: use-or-lose accrual-change [OPTIONS]                                    
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│    --year            <int>    Leave year. Defaults to the leave year         │
│                               containing --as-of.                            │
│ *  --as-of           <str>    Effective date YYYY-MM-DD or today. [required] │
│ *  --category        <str>    Automatic accrual category: annual or sick.    │
│                               [required]                                     │
│ *  --hours           <float>  New hours earned per pay period from --as-of   │
│                               forward.                                       │
│                               [required]                                     │
│    --reason          <str>    Reason for the accrual-rate change.            │
│    --json                     Emit machine-readable JSON.                    │
│    --data-dir        <path>   Data directory override.                       │
│    --help                     Show this message and exit.                    │
╰──────────────────────────────────────────────────────────────────────────────╯

===== force-balance =====
                                                                                
 Usage: use-or-lose force-balance [OPTIONS]                                     
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --date            <str>    Effective date YYYY-MM-DD or today. [required] │
│ *  --category        <str>    Leave category whose balance will be forced.   │
│                               [required]                                     │
│ *  --hours           <float>  Required balance as of the effective date.     │
│                               [required]                                     │
│ *  --comment         <str>    Required explanation for the adjustment.       │
│                               [required]                                     │
│    --json                     Emit machine-readable JSON.                    │
│    --data-dir        <path>   Data directory override.                       │
│    --help                     Show this message and exit.                    │
╰──────────────────────────────────────────────────────────────────────────────╯

===== check-for-updates =====
                                                                                
 Usage: use-or-lose check-for-updates [OPTIONS]                                 
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --json          Emit machine-readable JSON.                                  │
│ --help          Show this message and exit.                                  │
╰──────────────────────────────────────────────────────────────────────────────╯

===== expirations =====
                                                                                
 Usage: use-or-lose expirations [OPTIONS]                                       
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --year                      <int>   Leave year; defaults to the year         │
│                                     containing today.                        │
│ --within-pay-periods        <int>   Only include lots expiring within this   │
│                                     many pay periods.                        │
│ --category                  <str>   Only include one expiring leave          │
│                                     category.                                │
│ --json                              Emit machine-readable JSON.              │
│ --data-dir                  <path>  Data directory override.                 │
│ --as-of                     <str>   Historical or prospective as-of date     │
│                                     YYYY-MM-DD; default today.               │
│ --help                              Show this message and exit.              │
╰──────────────────────────────────────────────────────────────────────────────╯

===== expiration-extend =====
                                                                                
 Usage: use-or-lose expiration-extend [OPTIONS]                                 
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --id              <str>   Earned transaction ID. [required]               │
│ *  --new-date        <str>   New expiration date YYYY-MM-DD. [required]      │
│ *  --reason          <str>   Reason for the extension. [required]            │
│    --json                    Emit machine-readable JSON.                     │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== reconcile =====
                                                                                
 Usage: use-or-lose reconcile [OPTIONS]                                         
                                                                                
 Add or update one transaction using payroll reconciliation semantics.          
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --date                                      <str>    Transaction date     │
│                                                         YYYY-MM-DD or today. │
│                                                         [required]           │
│ *  --category                                  <str>    Leave category.      │
│                                                         [required]           │
│ *  --direction                                 <str>    Transaction          │
│                                                         direction.           │
│                                                         [required]           │
│ *  --hours                                     <float>  Reconciled hours.    │
│                                                         [required]           │
│ *  --reason                                    <str>    Reason for the       │
│                                                         reconciliation.      │
│                                                         [required]           │
│    --status                                    <str>    Transaction status.  │
│                                                         [default:            │
│                                                         reconciled]          │
│    --source                                    <str>    Transaction source.  │
│                                                         [default:            │
│                                                         clocking-report]     │
│    --id                                        <str>    Transaction ID to    │
│                                                         update when multiple │
│                                                         active matches       │
│                                                         exist.               │
│    --json                                               Emit                 │
│                                                         machine-readable     │
│                                                         JSON.                │
│    --data-dir                                  <path>   Data directory       │
│                                                         override.            │
│    --acknowledge-fml…    --no-acknowledge-…             Confirm same-day     │
│                                                         manual FMLA is       │
│                                                         additional non-PPL   │
│                                                         use.                 │
│                                                         [default:            │
│                                                         no-acknowledge-fmla… │
│    --help                                               Show this message    │
│                                                         and exit.            │
╰──────────────────────────────────────────────────────────────────────────────╯

===== list =====
                                                                                
 Usage: use-or-lose list [OPTIONS]                                              
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year                              <int>   Leave year. [required]        │
│    --show-transaction-ids,--Sh…                Show transaction IDs in       │
│                                                human-readable output.        │
│    --json                                      Emit machine-readable JSON.   │
│    --data-dir                          <path>  Data directory override.      │
│    --help                                      Show this message and exit.   │
╰──────────────────────────────────────────────────────────────────────────────╯

===== years =====
                                                                                
 Usage: use-or-lose years [OPTIONS]                                             
                                                                                
 List backend-recognized leave years and visible leave categories.              
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --json                    Emit machine-readable JSON.                        │
│ --data-dir        <path>  Data directory override.                           │
│ --help                    Show this message and exit.                        │
╰──────────────────────────────────────────────────────────────────────────────╯

===== starting-balance =====
                                                                                
 Usage: use-or-lose starting-balance [OPTIONS] COMMAND [ARGS]...                
                                                                                
 Manage leave year starting balances.                                           
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --help          Show this message and exit.                                  │
╰──────────────────────────────────────────────────────────────────────────────╯
╭─ Commands ───────────────────────────────────────────────────────────────────╮
│ set  Set one starting balance, retaining only the final value.               │
╰──────────────────────────────────────────────────────────────────────────────╯

===== balance =====
                                                                                
 Usage: use-or-lose balance [OPTIONS]                                           
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --year                               <int>   Leave year. Defaults to the     │
│                                              leave year containing --as-of   │
│                                              or today.                       │
│ --as-of                              <str>   Compute balances through this   │
│                                              date YYYY-MM-DD, today, or      │
│                                              leave-year-end.                 │
│ --project        --no-project                Deprecated compatibility flag;  │
│                                              projection is enabled by        │
│                                              --project-to or --use-or-lose.  │
│                                              [default: no-project]           │
│ --project-to                         <str>   Projection end date YYYY-MM-DD, │
│                                              today, or leave-year-end.       │
│                                              Defaults to leave year end when │
│                                              projection is enabled.          │
│ --use-or-lose    --no-use-or-lose            Show projected annual carryover │
│                                              and use-or-lose amounts at year │
│                                              end.                            │
│                                              [default: no-use-or-lose]       │
│ --json                                       Emit machine-readable JSON.     │
│ --data-dir                           <path>  Data directory override.        │
│ --help                                       Show this message and exit.     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== use-or-lose =====
                                                                                
 Usage: use-or-lose use-or-lose [OPTIONS]                                       
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --year            <int>   Leave year. Defaults to the current leave year.    │
│ --json                    Emit machine-readable JSON.                        │
│ --data-dir        <path>  Data directory override.                           │
│ --help                    Show this message and exit.                        │
╰──────────────────────────────────────────────────────────────────────────────╯

===== pay-period =====
                                                                                
 Usage: use-or-lose pay-period [OPTIONS]                                        
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year                      <int>   Leave year. [required]                │
│ *  --date                      <str>   Date inside the pay period YYYY-MM-DD │
│                                        or today.                             │
│                                        [required]                            │
│    --daily       --no-daily            Show activity for each day in the pay │
│                                        period.                               │
│                                        [default: no-daily]                   │
│    --json                              Emit machine-readable JSON.           │
│    --data-dir                  <path>  Data directory override.              │
│    --help                              Show this message and exit.           │
╰──────────────────────────────────────────────────────────────────────────────╯

===== pay-periods =====
                                                                                
 Usage: use-or-lose pay-periods [OPTIONS]                                       
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year            <int>   Leave year. [required]                          │
│    --json                    Emit machine-readable JSON.                     │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== month =====
                                                                                
 Usage: use-or-lose month [OPTIONS]                                             
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year                 <int>   Leave year. [required]                     │
│ *  --month                <int>   Calendar month number, 1-12. [required]    │
│    --json                         Emit machine-readable JSON.                │
│    --data-dir             <path>  Data directory override.                   │
│    --calendar-year        <int>   Display this calendar year when it differs │
│                                   from the ledger year.                      │
│    --help                         Show this message and exit.                │
╰──────────────────────────────────────────────────────────────────────────────╯

===== compare-leave-balances =====
                                                                                
 Usage: use-or-lose compare-leave-balances [OPTIONS]                            
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --category        <str>   Leave category to compare across all available  │
│                              leave years.                                    │
│                              [required]                                      │
│    --as-of           <str>   Comparison date YYYY-MM-DD or today.            │
│                              [default: today]                                │
│    --json                    Emit machine-readable JSON.                     │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== export-data =====
                                                                                
 Usage: use-or-lose export-data [OPTIONS]                                       
                                                                                
 Export useorlose data to a portable JSON archive.                              
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --output          <path>  Output JSON archive path. [required]            │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== import-data =====
                                                                                
 Usage: use-or-lose import-data [OPTIONS]                                       
                                                                                
 Import a schema-v1 JSON archive or a single leave-year backup.                 
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --input                                     <path>  Input JSON archive path  │
│                                                     (required unless         │
│                                                     recovering).             │
│ --overwrite               --no-overwrite            Replace included files,  │
│                                                     creating backups first.  │
│                                                     [default: no-overwrite]  │
│ --merge                   --no-merge                Merge compatible leave   │
│                                                     years; stop on           │
│                                                     accounting conflicts.    │
│                                                     [default: no-merge]      │
│ --data-dir                                  <path>  Data directory override. │
│ --dry-run                 --no-dry-run              Review a complete        │
│                                                     candidate without        │
│                                                     writing files.           │
│                                                     [default: no-dry-run]    │
│ --json                                              Emit a machine-readable  │
│                                                     preview or result.       │
│ --expected-fingerprint                      <str>   Reject apply if the      │
│                                                     reviewed inputs changed. │
│ --recover                 --no-recover              Restore the files from   │
│                                                     an interrupted import.   │
│                                                     [default: no-recover]    │
│ --help                                              Show this message and    │
│                                                     exit.                    │
╰──────────────────────────────────────────────────────────────────────────────╯

===== import-wms-http =====
                                                                                
 Usage: use-or-lose import-wms-http [OPTIONS]                                   
                                                                                
 Import a FRC-E WMS HTTP leave report from HTML.                                
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --input           <path>  Input WMS clocking HTML report path. [required] │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== correct =====
                                                                                
 Usage: use-or-lose correct [OPTIONS]                                           
                                                                                
 Update a transaction in place, retaining only its final values.                
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│    --id                                         <str>    Transaction ID to   │
│                                                          correct             │
│                                                          (YYYYMMDD-NNN).     │
│ *  --hours                                      <float>  Corrected hours to  │
│                                                          record.             │
│                                                          [required]          │
│ *  --reason                                     <str>    Reason for          │
│                                                          correction.         │
│                                                          [required]          │
│    --date                                       <str>    Optional corrected  │
│                                                          transaction date    │
│                                                          YYYY-MM-DD or       │
│                                                          today.              │
│    --category                                   <str>    Optional corrected  │
│                                                          transaction         │
│                                                          category.           │
│    --direction                                  <str>    Optional corrected  │
│                                                          direction           │
│                                                          (earned/used/worke… │
│    --search-date                                <str>    Find transaction by │
│                                                          this transaction    │
│                                                          date YYYY-MM-DD or  │
│                                                          today.              │
│    --search-type                                <str>    Find transaction by │
│                                                          this transaction    │
│                                                          category/type.      │
│    --preview             --no-preview                    Preview the         │
│                                                          correction without  │
│                                                          writing changes.    │
│                                                          [default:           │
│                                                          no-preview]         │
│    --json                                                Emit                │
│                                                          machine-readable    │
│                                                          JSON.               │
│    --show-transactio…                                    Show transaction    │
│                                                          IDs in              │
│                                                          human-readable      │
│                                                          output.             │
│    --data-dir                                   <path>   Data directory      │
│                                                          override.           │
│    --acknowledge-fml…    --no-acknowledge-f…             Confirm same-day    │
│                                                          manual FMLA is      │
│                                                          additional non-PPL  │
│                                                          use.                │
│                                                          [default:           │
│                                                          no-acknowledge-fml… │
│    --help                                                Show this message   │
│                                                          and exit.           │
╰──────────────────────────────────────────────────────────────────────────────╯

===== void =====
                                                                                
 Usage: use-or-lose void [OPTIONS]                                              
                                                                                
 Delete a transaction. The command name is retained for compatibility.          
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --id                                <str>   Transaction ID to delete      │
│                                                (YYYYMMDD-NNN).               │
│                                                [required]                    │
│    --reason                            <str>   Optional reason for deleting  │
│                                                the transaction (not stored). │
│    --json                                      Emit machine-readable JSON.   │
│    --show-transaction-ids,--Sh…                Show transaction IDs in       │
│                                                human-readable output.        │
│    --data-dir                          <path>  Data directory override.      │
│    --help                                      Show this message and exit.   │
╰──────────────────────────────────────────────────────────────────────────────╯

===== rollover =====
                                                                                
 Usage: use-or-lose rollover [OPTIONS]                                          
                                                                                
 Create from the prior year using the same service as init --from-year.         
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --from-year                               <int>   Explicit immediately    │
│                                                      previous leave year.    │
│                                                      [required]              │
│ *  --to-year                                 <int>   New destination leave   │
│                                                      year (create only).     │
│                                                      [required]              │
│    --preview                 --no-preview            Read-only carryover     │
│                                                      preview.                │
│                                                      [default: no-preview]   │
│    --json                                            Emit machine-readable   │
│                                                      JSON.                   │
│    --data-dir                                <path>  Data directory          │
│                                                      override.               │
│    --pay-periods                             <int>   Explicit agency         │
│                                                      schedule: 26 or 27      │
│                                                      periods.                │
│    --expected-fingerprint                    <str>   Require the fingerprint │
│                                                      returned by preview.    │
│    --help                                            Show this message and   │
│                                                      exit.                   │
╰──────────────────────────────────────────────────────────────────────────────╯

===== carryover-reconcile =====
                                                                                
 Usage: use-or-lose carryover-reconcile [OPTIONS]                               
                                                                                
 Explicitly refresh generated carryovers, preserving genuine activity.          
                                                                                
 Backups and a recoverable journal protect multi-year apply. --recover rolls    
 an interrupted operation back; preview and ordinary reads never repair files.  
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year                                       <int>   First linked year to │
│                                                         reconcile; includes  │
│                                                         all dependent        │
│                                                         successors.          │
│                                                         [required]           │
│    --preview              --no-preview                  Preview all changes  │
│                                                         without writing.     │
│                                                         [default:            │
│                                                         no-preview]          │
│    --expected-fingerp…                          <str>   Fingerprint from the │
│                                                         reviewed preview.    │
│    --repair-openings      --no-repair-openi…            Explicitly remove    │
│                                                         legacy mirrored      │
│                                                         opening rows without │
│                                                         changing metadata.   │
│                                                         [default:            │
│                                                         no-repair-openings]  │
│    --recover              --no-recover                  Restore originals    │
│                                                         from an interrupted  │
│                                                         reconciliation       │
│                                                         journal.             │
│                                                         [default:            │
│                                                         no-recover]          │
│    --json                                                                    │
│    --data-dir                                   <path>                       │
│    --help                                               Show this message    │
│                                                         and exit.            │
╰──────────────────────────────────────────────────────────────────────────────╯

===== snapshot =====
                                                                                
 Usage: use-or-lose snapshot [OPTIONS]                                          
                                                                                
 Read-only accounting snapshot for charts, analytics, and integrations.         
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --year            <int>   Leave year to resolve with its explicit         │
│                              carryover ancestry.                             │
│                              [required]                                      │
│    --json                                                                    │
│    --data-dir        <path>                                                  │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯

===== holidays =====
                                                                                
 Usage: use-or-lose holidays [OPTIONS]                                          
                                                                                
 Manage federal holiday data: generate, list, import-ics.                       
                                                                                
 - `generate`: generate using python-holidays and write cache.                  
 - `list`: print cached holidays.                                               
 - `import-ics`: import an OPM ICS file (file path required).                   
                                                                                
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ *  --action          <str>   Action: generate|list|import-ics [required]     │
│ *  --year            <int>   Year for the holiday action. [required]         │
│    --file            <str>   Path to ICS file for import-ics.                │
│    --data-dir        <path>  Data directory override.                        │
│    --help                    Show this message and exit.                     │
╰──────────────────────────────────────────────────────────────────────────────╯


```

## CLI Detailed Help

This section provides complete usage examples and command syntax for the `use-or-lose` CLI.

Usage:

	use-or-lose COMMAND [OPTIONS]

Commands and common options:

	init
		Create a new leave year using independent manual balances or explicit prior-year carryover.

		Syntax:
			use-or-lose init --year YEAR --leave-year-start YYYY-MM-DD|today [--annual-accrual FLOAT] [--annual-start FLOAT] [--sick-start FLOAT] [--comp-start FLOAT] [--credit-start FLOAT] [--travel-comp-start FLOAT] [--holiday-source python_holidays|opm_ics] [--holiday-ics-url URL] [--data-dir PATH]

		Defaults:
			--annual-accrual 6.0
			--annual-start 0.0
			--sick-start 0.0
			--comp-start 0.0
			--credit-start 0.0
			--travel-comp-start 0.0
			--time-off-award-start 0.0
			--religious-comp-start 0.0
			--restored-annual-start 0.0
			--holiday-source python_holidays
			--holiday-ics-url https://www.opm.gov/policy-data-oversight/pay-leave/federal-holidays/holidays.ics
			--data-dir (platform default; see Global notes)

		Notes:
			- If `config.json`, a leave-year file, or the holiday cache already exists, `init` preserves the existing file and creates any missing ones.

		Example:
			use-or-lose init --year 2026 --leave-year-start 2026-01-11 --annual-accrual 6 --annual-start 120 --sick-start 180 --data-dir ~/.local/share/use-or-lose

		Optional OPM ICS holiday import:
			use-or-lose init --year 2026 --leave-year-start 2026-01-11 --annual-accrual 6 --annual-start 120 --sick-start 180 --holiday-source opm_ics --holiday-ics-url https://www.opm.gov/policy-data-oversight/pay-leave/federal-holidays/holidays.ics --data-dir ~/.local/share/use-or-lose

	add
		Add a transaction to a leave year ledger.

		Syntax:
			use-or-lose add [--year YEAR] --date YYYY-MM-DD|today --category CATEGORY (--earned HOURS | --used HOURS | --worked HOURS | --adjusted HOURS) [--description TEXT] [--status STATUS] [--source SOURCE] [--authoritative] [--json] [--show-transaction-ids] [--data-dir PATH]

		Defaults:
			--status planned
			--source manual
			--data-dir (platform default; see Global notes)

		Notes:
			- `--year` is optional; if omitted, the leave year is inferred from the transaction date using each leave-year file's `leave_year_start` and `leave_year_end`.
			- `--date` accepts `today` as shorthand for the current local date.
			- Exactly one of `--earned`, `--used`, `--worked`, or `--adjusted` must be provided.
			- `--authoritative` removes transactions with the same date, category, and direction before adding the new transaction.
			- `--json` emits the created transaction ID and any replaced transaction IDs.
			- Transaction IDs are hidden by default in human-readable output. Use `--show-transaction-ids` or `--ShowTransactionIDs` when needed.
			- Valid categories include: annual, sick, overtime, comp, credit, travel_comp, admin, lwop, military, court, religious_comp, time_off_award, excused, holiday, flex, other, restored_annual, ppl, fmla.

		Examples:
			use-or-lose add --date 2026-03-10 --category annual --used 4 --description "Medical appointment"
			use-or-lose add --date 2026-03-12 --category overtime --worked 3
			use-or-lose add --year 2026 --date 2026-03-10 --category annual --used 3 --status reconciled --authoritative --description "Actual leave used"

	accrual-change
		Change automatic annual or sick leave accrual hours per pay period from an effective date forward.

		Syntax:
			use-or-lose accrual-change [--year YEAR] --as-of YYYY-MM-DD|today --category annual|sick --hours HOURS [--reason TEXT] [--json] [--data-dir PATH]

		Notes:
			- `--year` is optional; if omitted, the leave year is inferred from `--as-of`.
			- `--category` must be `annual` or `sick`; other leave categories do not have automatic pay-period accrual rows.
			- The command records an `accrual_rate_changes` entry in the leave-year file.
			- Existing automatic accrual transactions on or after `--as-of` are updated to the applicable rate. Older data files with missing automatic accrual rows are backfilled using the stored rate changes.
			- Use this when an employee moves from one accrual tier to another mid-year, such as annual leave changing from 4 to 6 hours per pay period.

		Example:
			use-or-lose accrual-change --year 2026 --as-of 2026-07-12 --category annual --hours 6 --reason "15-year service accrual"

	force-balance
		Force one category to an exact balance as of a date by recording an auditable adjustment.

		Syntax:
			use-or-lose force-balance --date YYYY-MM-DD|today --category CATEGORY --hours HOURS --comment TEXT [--json] [--data-dir PATH]

	expirations
		Show individually tracked expiring-leave lots and reminder totals.

		Syntax:
			use-or-lose expirations [--year YEAR] [--within-pay-periods N] [--category comp|travel_comp|restored_annual|time_off_award|ppl] [--as-of YYYY-MM-DD] [--json] [--data-dir PATH]

		Notes:
			- Uses consume the lot with the earliest expiration first and retain `earned_transaction_id` links.
			- Comp, travel comp, and restored annual leave are enabled by default. Time-off awards can be enabled in `config.json` when agency policy sets an expiration.
			- Expiration periods, actions, extension permission, and reminder thresholds are configurable under `rules` in `config.json`.
			- Active expiration lots carry into the next leave year individually during `rollover`.

	expiration-extend
		Extend an eligible earned lot and record the reason.

		Syntax:
			use-or-lose expiration-extend --id TRANSACTION_ID --new-date YYYY-MM-DD --reason TEXT [--json] [--data-dir PATH]

	check-for-updates
		Check the last successfully published installer build and report whether it differs from the installed build.

		Syntax:
			use-or-lose check-for-updates [--json]

	reconcile
		Add or update a transaction from a payroll, clocking, or recurring reconciliation source.

		Syntax:
			use-or-lose reconcile --date YYYY-MM-DD|today --category CATEGORY --direction DIRECTION --hours HOURS --reason TEXT [--status STATUS] [--source SOURCE] [--id TRANSACTION_ID] [--json] [--data-dir PATH]

		Defaults:
			--status reconciled
			--source clocking-report

		Notes:
			- The leave year is inferred from the transaction date using each leave-year file's `leave_year_start` and `leave_year_end`.
			- If no transaction exists for the same date, category, and direction, a new transaction is added.
			- If exactly one match exists, it is updated in place and only the final values are stored.
			- If multiple matches exist, the command exits without writing and prints the matching IDs; rerun with `--id TRANSACTION_ID` to choose one.
			- `--json` emits a machine-readable result for automation.

		Example:
			use-or-lose reconcile --date 2026-03-10 --category credit --direction earned --hours 1.5 --status reconciled --source clocking-report --reason "March clocking report"

	starting-balance
		Set a leave year's starting balance for one category.

		Syntax:
			use-or-lose starting-balance set --year YEAR --category CATEGORY --hours HOURS --reason TEXT [--data-dir PATH]

		Notes:
			- The command updates `starting_balances[CATEGORY]` in the leave-year JSON.
			- Only the final starting balance is stored; prior values and reasons are not retained.
			- If `carryover_from_previous_year[CATEGORY]` still equals the old starting balance, it is updated to the new value too.
			- Existing JSON backups are created before the leave-year file is rewritten.

		Example:
			use-or-lose starting-balance set --year 2026 --category annual --hours 193.6 --reason "Corrected imported starting balance"

	export-data
		Export config, leave year files, and holiday cache to a portable JSON archive.

		Syntax:
			use-or-lose export-data --output PATH [--data-dir PATH]

	import-data
		Import an archive created by `export-data` or a single leave-year backup JSON file.

		Syntax:
			use-or-lose import-data --input PATH [--merge | --overwrite] [--data-dir PATH]

		Notes:
			- Existing files are preserved by default.
			- Use `--merge` to add imported transactions whose IDs are not already present. Current transactions win when IDs match; existing config and holiday-cache files are preserved.
			- Use `--overwrite` to replace existing files; overwritten files are backed up first.
			- Single leave-year backup files with top-level `leave_year`, `transactions`, and `pay_periods` fields are imported into `leave_years/YEAR.json` for backwards compatibility.

	import-wms-http
		Import a FRC-E WMS HTTP Leave Report from HTML.

		Syntax:
			use-or-lose import-wms-http --input PATH [--data-dir PATH]

		Notes:
			- The importer reads the WMS clocking HTML report directly and maps each supported WMS leave code through a single rule table in `useorlose/wms_import.py`.
			- Matching transactions in the target leave year are replaced authoritatively; automatic accrual transactions and unrelated transaction categories are left alone.
			- If the report belongs to a leave year that does not yet exist, Use or Lose creates that leave year file before importing the transactions.
			- Unsupported leave codes raise an error so new WMS leave types can be added explicitly rather than silently misfiled.
			- Import failures provide a copyable diagnostic, GitHub issue URL, and instructions to attach the original HTML report.

	list
		List active transactions for a leave year.

		Syntax:
			use-or-lose list --year YEAR [--json] [--show-transaction-ids] [--data-dir PATH]

		Notes:
			- Transaction IDs are hidden by default in human-readable output. Use `--show-transaction-ids` or `--ShowTransactionIDs` when you need them for correction or deletion.
			- Legacy voided transactions are automatically removed from the data file when it is loaded.

	years
		List backend-recognized leave years and visible leave categories.

		Syntax:
			use-or-lose years [--json] [--data-dir PATH]

		Notes:
			- The GUI uses this command instead of inspecting leave-year files directly.
			- Invalid leave-year files are reported as warnings and are not offered for selection.

	set-day
		Authoritatively set signed leave values for one day.

		Syntax:
			use-or-lose set-day --date YYYY-MM-DD|today --authoritative [--json] [--data-dir PATH] [--annual HOURS] [--sick HOURS] [--credit HOURS] [--comp HOURS] [--travel-comp HOURS] [--overtime HOURS] [--admin HOURS] [--lwop HOURS] [--military HOURS] [--court HOURS] [--religious-comp HOURS] [--time-off-award HOURS] [--excused HOURS] [--holiday HOURS] [--flex HOURS] [--other HOURS] [--restored-annual HOURS]

		Notes:
			- This command is intended for GUI and automation use.
			- `--authoritative` is required.
			- Positive values are earned or worked. Negative values are used. Zero clears active values for the supplied category on that date.
			- Only supplied categories are changed.
			- The command infers the leave year from `--date`.

	balance
	Show leave balances for a year, optionally as of a given date, projected to a future date, and/or with use-or-lose calculations.

	Syntax:
		use-or-lose balance [--year YEAR] [--as-of YYYY-MM-DD|today|leave-year-end] [--project] [--project-to YYYY-MM-DD|today|leave-year-end] [--use-or-lose] [--json] [--data-dir PATH]

	Notes:
		- `--year YEAR` is optional. If omitted, the leave year is inferred from `--as-of`; when `--as-of` is omitted or set to `leave-year-end`, it is inferred from today.
		- `--as-of YYYY-MM-DD|today|leave-year-end` computes balances using only transactions on or before that date. Future `--as-of` dates include automatic annual and sick accruals through that date.
		- When `--as-of` is omitted, balances are calculated through today.
		- `init` creates automatic annual and sick leave accrual transactions for the full leave year. Balance commands compute missing accrual rows in memory for older files.
		- `--project-to YYYY-MM-DD|today|leave-year-end` projects accruals through the specified date.
		- `--use-or-lose` prints projected annual carryover and the amount that would be lost at year end based on the configured carryover limit; it enables year-end projection.
		- `--project` is retained for existing scripts, but is no longer required for normal projection workflows.
		- `--json` emits balances, use-or-lose values, and automatic accrual posting details.
		- Federal employees earn annual and sick leave automatically each pay period; this tool uses the leave year pay periods and configured accrual rates to create and project those accrual rows.

  compare-leave-balances
    Compare one leave category across every leave year that has data.

    Syntax:
      use-or-lose compare-leave-balances --category CATEGORY [--as-of YYYY-MM-DD|today] [--json] [--data-dir PATH]

    Notes:
      - `--category` selects the leave type to compare across all years with data.
      - `--as-of` defaults to today and determines the balance date used for each year.
      - Overtime is compared as worked hours rather than a leave balance.
      - `--json` emits the year/value series and axis metadata used by the GUI comparison charts.

    Example:
      use-or-lose compare-leave-balances --category annual --as-of 2026-07-14 --json

	use-or-lose
		Show year-end annual carryover and use-or-lose for a leave year.

		Syntax:
			use-or-lose use-or-lose [--year YEAR] [--json] [--data-dir PATH]

		Notes:
			- `--year YEAR` is optional. If omitted, the current leave year is inferred from today.
			- The command always computes the leave year’s final day projection.
			- `--json` emits the same projected balance payload used by `use-or-lose balance --use-or-lose`.
			- `use-or-lose use-or-loose` is accepted as a compatibility alias.

	pay-period
		Show earned, used, net leave, overtime worked, optional daily activity, and ending balances for the pay period containing a date.

		Syntax:
			use-or-lose pay-period --year YEAR --date YYYY-MM-DD|today [--daily] [--json] [--data-dir PATH]

		Notes:
			- Current leave-year files already contain automatic annual and sick accrual rows. Older files are resolved in memory for the containing pay period before totals are calculated.
			- Overtime is shown as `worked`, which is the amount expected for that pay period's paycheck.
			- `--daily` prints one row for every day in the pay period, including days with no activity.
			- `--json` emits pay period metadata, activity totals, ending balances, and automatic accrual posting details.

	pay-periods
		Show earned, used, worked totals, and ending balances for every pay period in the leave year.

		Syntax:
			use-or-lose pay-periods --year YEAR [--json] [--data-dir PATH]

		Notes:
			- Current leave-year files already contain automatic annual and sick accrual rows. Older files are resolved in memory through the final pay period accrual date before totals are calculated.
			- `--json` emits one structured summary per pay period.

	month
		Show calendar days, leave entries, holidays, display lines, and pay-period totals for one month.

		Syntax:
			use-or-lose month --year YEAR --month MONTH [--json] [--data-dir PATH]

		Notes:
			- `--month` is a number from 1 to 12.
			- The output covers full Sunday-to-Saturday calendar weeks around the display month.
			- Current leave-year files already contain automatic annual and sick accrual rows. Older files are resolved in memory through the calendar range before totals are calculated.
			- `--json` emits month bounds, calendar bounds, daily entries, display lines, holiday names, pay days, pay-period-end dates, pay-period totals, current balances, projected balances, use-or-lose values, and automatic accrual posting details.

activity
	Show earned, used, and net leave activity for one day.

	Syntax:
		use-or-lose activity --year YEAR --date YYYY-MM-DD|today [--json] [--data-dir PATH]

	Notes:
		- `--json` emits earned, used, and net activity mappings for the date.
Global notes:

	Data directory:
		- Linux: `~/.local/share/use-or-lose`, or `$XDG_DATA_HOME/use-or-lose` if `XDG_DATA_HOME` is non-empty.
		  macOS follows the same resolver rules; there is no macOS-specific location.
		- Windows: `%LOCALAPPDATA%\use-or-lose`. If `LOCALAPPDATA` is unset or empty, the CLI uses
		  `%XDG_DATA_HOME%\use-or-lose` if `XDG_DATA_HOME` is non-empty, otherwise `~\AppData\Local\use-or-lose`.
		- The application creates timestamped backups of JSON files before modifying them.
		- All writes are atomic using temporary file replacement.

	Exit codes:
		0   Success
		1   General error
		2   Syntax or usage error
		3   JSON validation error
		4   File read/write error

For the full project specification and rules, see the project documentation or the repository spec.


## JSON Output Reference

This chapter documents the machine-readable output produced by commands that accept `--json`.
It is intended as a programming reference for scripts, agents, dashboards, and import/reconciliation workflows.

General rules:

- JSON is written to standard output as a single JSON document.
- JSON mode uses plain output rather than Rich formatting, so output can be parsed directly by tools such as `jq` or Python's `json` module.
- Diagnostic errors are still written as human-readable messages unless otherwise noted.
- A successful JSON command exits with code `0`.
- Validation failures, ambiguous commands, missing files, and usage errors keep the same exit codes documented elsewhere in this README.
- Commands that modify data still create backups and perform atomic writes exactly as they do in human-readable mode.
- Field names are stable for automation. New fields may be added in later versions, so consumers should ignore unknown fields.
- Hour values are JSON numbers and represent decimal hours.
- Date values are ISO `YYYY-MM-DD` strings. CLI date options also accept `today` as shorthand for the current local date. Timestamps are ISO date-time strings as produced by Python.
- Category and direction values use the same names as the CLI: for example `annual`, `sick`, `credit`, `earned`, `used`, `worked`, `forced_increase`, `forced_decrease`, and `starting_balance`.

Commands with native JSON output:

- `add`
- `accrual-change`
- `force-balance`
- `expirations`
- `expiration-extend`
- `check-for-updates`
- `reconcile`
- `correct`
- `void`
- `balance`
- `pay-period`
- `pay-periods`
- `month`
- `activity`
- `validate`
- `rollover`
- `compare-leave-balances`
- `list`
- `years`

Commands without `--json`:

- `init`
- `starting-balance set`
- `export-data`
- `import-data`
- `import-wms-http`
- `types`
- `holidays`
- `help`

### Shared Objects

Transaction object:

```json
{
  "id": "20260310-001",
  "date": "2026-03-10",
  "category": "annual",
  "direction": "used",
  "hours": 4.0,
  "description": "Medical appointment",
  "status": "planned",
  "source": "manual",
  "created_at": "2026-06-30T01:00:00.000000",
  "updated_at": "2026-06-30T01:00:00.000000",
  "expiration_date": null,
  "expiration_pay_period": null,
  "earned_transaction_id": null
}
```

Transaction fields:

- `id`: Unique transaction ID, generated from transaction date plus a sequence number.
- `date`: Transaction date.
- `category`: Leave category.
- `direction`: Transaction direction.
- `hours`: Decimal hours.
- `description`: Free-text description.
- `status`: Transaction status.
- `source`: Transaction source, such as `manual`, `clocking-report`, `wms-http`, or `correction`.
- `created_at`: Creation timestamp.
- `updated_at`: Last update timestamp.
- `expiration_date`: Expiration date for expiring leave categories, or `null`.
- `expiration_pay_period`: Expiration pay period number, or `null`.
- `earned_transaction_id`: Linked earned transaction ID for expiration workflows, or `null`.

Legacy `void`, `void_reason`, `replaces_transaction_id`, `correction_reason`, and `reconcile_history` fields are removed automatically. Transactions marked as void are deleted from the active leave-year data file.

Balance map:

```json
{
  "admin": 0.0,
  "annual": 30.0,
  "comp": 0.0,
  "credit": 0.0,
  "sick": 36.0
}
```

Balance maps use category names as keys and decimal hour values as values. They may include all known categories, even when values are zero.

Activity object:

```json
{
  "earned": {
    "annual": 6.0,
    "sick": 4.0
  },
  "used": {
    "annual": 4.0
  },
  "worked": {},
  "net": {
    "annual": 2.0,
    "sick": 4.0
  }
}
```

Activity maps use category names as keys and decimal hour totals as values.

Pay period object:

```json
{
  "pay_period_number": 1,
  "start_date": "2026-01-11",
  "end_date": "2026-01-24",
  "accrual_date": "2026-01-24"
}
```

The pay period object comes from the leave-year file's `pay_periods` list.

### `add --json`

Command:

```bash
use-or-lose add --year 2026 --date 2026-03-10 --category annual --used 4 --description "Medical appointment" --json
```

Success output:

```json
{
  "action": "added",
  "year": 2026,
  "transaction_id": "20260310-001",
  "transaction": {
    "id": "20260310-001",
    "date": "2026-03-10",
    "category": "annual",
    "direction": "used",
    "hours": 4.0,
    "description": "Medical appointment",
    "status": "planned",
    "source": "manual",
    "created_at": "2026-06-30T01:00:00.000000",
    "updated_at": "2026-06-30T01:00:00.000000",
    "expiration_date": null,
    "expiration_pay_period": null,
    "earned_transaction_id": null
  },
  "replaced_transaction_ids": [],
  "automatic_accruals_posted": 0
}
```

Fields:

- `action`: Always `added`.
- `year`: Leave year file written.
- `transaction_id`: ID of the created transaction.
- `transaction`: Full created transaction object.
- `replaced_transaction_ids`: IDs removed by `--authoritative`. Empty when `--authoritative` does not replace anything.
- `automatic_accruals_posted`: Always `0` for `add`; included for consistency with workflow consumers.

### `reconcile --json`

Command:

```bash
use-or-lose reconcile --date 2026-03-10 --category credit --direction earned --hours 1.5 --reason "March clocking report" --json
```

Success output when a transaction is added:

```json
{
  "action": "added",
  "year": 2026,
  "transaction_id": "20260310-001",
  "date": "2026-03-10",
  "category": "credit",
  "direction": "earned",
  "hours": 1.5,
  "status": "reconciled",
  "source": "clocking-report",
  "reason": "March clocking report"
}
```

Success output when exactly one matching active transaction is updated:

```json
{
  "action": "updated",
  "year": 2026,
  "transaction_id": "20260310-001",
  "date": "2026-03-10",
  "category": "credit",
  "direction": "earned",
  "hours": 1.5,
  "status": "reconciled",
  "source": "clocking-report",
  "reason": "March clocking report"
}
```

Ambiguous output:

```json
{
  "action": "ambiguous",
  "year": 2026,
  "date": "2026-03-10",
  "category": "credit",
  "direction": "earned",
  "matching_transaction_ids": [
    "20260310-001",
    "20260310-002"
  ],
  "message": "Multiple active matching transactions found; rerun with --id."
}
```

Ambiguous output exits with code `2`. No data is written. Rerun with `--id TRANSACTION_ID` to update a specific matching transaction.

Fields:

- `action`: `added`, `updated`, or `ambiguous`.
- `year`: Leave year inferred from `date`.
- `transaction_id`: Added or updated transaction ID. Not present for `ambiguous`.
- `matching_transaction_ids`: Candidate IDs for ambiguous matches.
- `date`, `category`, `direction`, `hours`, `status`, `source`, `reason`: Reconciled transaction values.
- `message`: Human-readable explanation for ambiguous JSON results.

When `action` is `updated`, the existing transaction is updated in place. Prior values are not retained.

### `correct --json`

Command:

```bash
use-or-lose correct --id 20260310-001 --hours 3 --reason "Only used 3 hours" --json
```

Success output:

```json
{
  "action": "corrected",
  "year": 2026,
  "original_transaction_id": "20260310-001",
  "transaction_id": "20260310-001",
  "transaction": {
    "id": "20260310-001",
    "date": "2026-03-10",
    "category": "annual",
    "direction": "used",
    "hours": 3.0,
    "description": "Only used 3 hours",
    "status": "reconciled",
    "source": "correction",
    "created_at": "2026-06-30T01:00:00.000000",
    "updated_at": "2026-06-30T01:00:00.000000",
    "expiration_date": null,
    "expiration_pay_period": null,
    "earned_transaction_id": null
  },
  "reason": "Only used 3 hours"
}
```

Preview command:

```bash
use-or-lose correct --id 20260310-001 --hours 3 --reason "Only used 3 hours" --preview --json
```

Preview output:

```json
{
  "action": "preview",
  "original_transaction_id": "20260310-001",
  "replacement": {
    "date": "2026-03-10",
    "category": "annual",
    "direction": "used",
    "hours": 3.0
  },
  "would_update_transaction_id": "20260310-001"
}
```

Fields:

- `action`: `corrected` or `preview`.
- `year`: Leave year written. Present for applied corrections.
- `original_transaction_id`: Corrected transaction ID.
- `transaction_id`: ID preserved by the in-place correction.
- `transaction`: Full final transaction object.
- `replacement`: Preview of the final values retained for compatibility with existing preview consumers.
- `would_update_transaction_id`: ID that would be updated by a preview.
- `reason`: Sanitized correction reason.

### `void --json`

Command:

```bash
use-or-lose void --id 20260310-002 --reason "Entered in error" --json
```

Success output:

```json
{
  "action": "deleted",
  "year": 2026,
  "transaction_id": "20260310-002",
  "deleted_transaction_ids": [
    "20260310-002"
  ],
  "reason": "Entered in error",
  "file": "/home/user/.local/share/use-or-lose/leave_years/2026.json"
}
```

Fields:

- `action`: Always `deleted`.
- `year`: Leave year file containing the transaction.
- `transaction_id`: Deleted transaction ID.
- `deleted_transaction_ids`: List containing the deleted ID.
- `reason`: Optional compatibility input echoed in the result; it is not retained.
- `file`: Leave-year JSON file path that was written.

### `balance --json`

Command:

```bash
use-or-lose balance --year 2026 --as-of 2026-03-10 --json
```

Success output:

```json
{
  "year": 2026,
  "as_of": "2026-03-10",
  "projected": false,
  "project_to": null,
  "balances": {
    "admin": 0.0,
    "annual": 30.0,
    "comp": 0.0,
    "credit": 0.0,
    "sick": 36.0
  },
  "automatic_accruals_posted": 0,
  "automatic_accruals_posted_through": "2026-03-10",
  "use_or_lose": null
}
```

Use-or-lose command:

```bash
use-or-lose balance --year 2026 --use-or-lose --json
use-or-lose use-or-lose --year 2026 --json
```

Both commands return the same payload schema. The dedicated `use-or-lose` command always projects to the leave year end and is the path used by the month report graphic and GUI.

### `use-or-lose --json`

Command:

```bash
use-or-lose use-or-lose --year 2026 --json
```

Success output:

```json
{
  "year": 2026,
  "as_of": "2027-01-09",
  "projected": true,
  "project_to": "2027-01-09",
  "balances": {
    "annual": 166.0,
    "sick": 124.0
  },
  "automatic_accruals_posted": 0,
  "automatic_accruals_posted_through": "2027-01-09",
  "use_or_lose": {
    "carryover_limit": 240.0,
    "annual_carryover": 166.0,
    "use_or_lose": 0.0
  }
}
```

Fields:

- `year`: Requested leave year.
- `as_of`: Always the leave year end date.
- `projected`: Always `true`.
- `project_to`: Leave year end date.
- `balances`: Projected balances at leave year end.
- `automatic_accruals_posted`: Number of automatic annual/sick accrual transactions computed in memory before calculating the projection.
- `automatic_accruals_posted_through`: Leave year end date used for automatic accrual posting.
- `use_or_lose`: Use-or-lose payload with carryover limit, projected annual carryover, and projected annual leave lost above the limit.

### `pay-period --json`

Command:

```bash
use-or-lose pay-period --year 2026 --date 2026-01-20 --daily --json
```

Success output:

```json
{
  "year": 2026,
  "date": "2026-01-20",
  "pay_period": {
    "pay_period_number": 1,
    "start_date": "2026-01-11",
    "end_date": "2026-01-24",
    "accrual_date": "2026-01-24"
  },
  "activity": {
    "pay_period": {
      "pay_period_number": 1,
      "start_date": "2026-01-11",
      "end_date": "2026-01-24",
      "accrual_date": "2026-01-24"
    },
    "earned": {
      "annual": 6.0,
      "sick": 4.0
    },
    "used": {},
    "worked": {},
    "net": {
      "annual": 6.0,
      "sick": 4.0
    }
  },
  "daily_activity": [
    {
      "date": "2026-01-11",
      "earned": {},
      "used": {},
      "net": {}
    }
  ],
  "ending_balances": {
    "annual": 16.0,
    "sick": 24.0
  },
  "automatic_accruals_posted": 0,
  "automatic_accruals_posted_through": "2026-01-24"
}
```

Fields:

- `year`: Requested leave year.
- `date`: Date used to select the pay period.
- `pay_period`: Pay period containing `date`.
- `activity`: Activity object for the whole pay period. This object also includes `pay_period`.
- `daily_activity`: List of per-day activity objects when `--daily` is passed; otherwise `null`.
- `ending_balances`: Balance map through the pay period end date.
- `automatic_accruals_posted`: Number of automatic annual/sick accrual transactions computed in memory for the period. For leave years initialized with current versions, this is usually `0` because `init` creates the full year's accrual rows.
- `automatic_accruals_posted_through`: Period accrual date or end date used for automatic accrual posting.

### `pay-periods --json`

Command:

```bash
use-or-lose pay-periods --year 2026 --json
```

Success output:

```json
{
  "year": 2026,
  "pay_periods": [
    {
      "pay_period": {
        "pay_period_number": 1,
        "start_date": "2026-01-11",
        "end_date": "2026-01-24",
        "pay_date": "2026-01-30",
        "accrual_date": "2026-01-24"
      },
      "activity": {
        "pay_period": {
          "pay_period_number": 1,
          "start_date": "2026-01-11",
          "end_date": "2026-01-24",
          "pay_date": "2026-01-30",
          "accrual_date": "2026-01-24"
        },
        "earned": {
          "annual": 6.0,
          "sick": 4.0
        },
        "used": {},
        "worked": {},
        "net": {
          "annual": 6.0,
          "sick": 4.0
        }
      },
      "ending_balances": {
        "annual": 16.0,
        "sick": 24.0
      }
    }
  ],
  "automatic_accruals_posted": 0,
  "automatic_accruals_posted_through": "2027-01-09"
}
```

Fields:

- `year`: Requested leave year.
- `pay_periods`: List of pay period summaries in leave-year order.
- `pay_periods[].pay_period`: Pay period object, including `pay_date`. Older data files that do not contain `pay_date` are normalized in command output.
- `pay_periods[].activity`: Activity object for that pay period.
- `pay_periods[].ending_balances`: Balance map through that pay period's end date.
- `automatic_accruals_posted`: Number of automatic annual/sick accrual transactions computed in memory before producing the summary. For leave years initialized with current versions, this is usually `0` because `init` creates the full year's accrual rows.
- `automatic_accruals_posted_through`: Final pay period accrual date or end date.

### `month --json`

Command:

```bash
use-or-lose month --year 2026 --month 7 --json
```

Selected output:

```json
{
  "year": 2026,
  "month": 7,
  "today": "2026-07-07",
  "month_start": "2026-07-01",
  "month_end": "2026-07-31",
  "calendar_start": "2026-06-28",
  "calendar_end": "2026-08-01",
  "days": [
    {
      "date": "2026-07-17",
      "in_display_month": true,
      "holiday_name": null,
      "is_today": false,
      "is_payday": true,
      "is_pay_period_end": false,
      "entries": [],
      "display_lines": []
    }
  ],
  "pay_periods": [
    {
      "number": 14,
      "start": "2026-07-12",
      "end": "2026-07-25",
      "pay_date": "2026-07-31",
      "touches_display_month": true,
      "totals": {}
    }
  ],
  "pay_dates": ["2026-07-17", "2026-07-31"],
  "pay_period_end_dates": ["2026-07-11", "2026-07-25"],
  "balance_as_of_today": {
    "as_of": "2026-07-07",
    "balances": {
      "annual": 80.0,
      "sick": 64.0
    }
  },
  "projected_balance": {
    "project_to": "2027-01-09",
    "balances": {
      "annual": 152.0,
      "sick": 112.0
    },
    "use_or_lose": {
      "carryover_limit": 240.0,
      "annual_carryover": 152.0,
      "use_or_lose": 0.0
    }
  }
}
```

Fields:

- `year`: Requested leave year.
- `month`: Requested calendar month number.
- `today`: Local date when the command ran.
- `month_start` / `month_end`: First and last date in the requested month.
- `calendar_start` / `calendar_end`: Sunday-to-Saturday display range around the requested month.
- `days`: One object per calendar day in the display range.
- `days[].is_payday`: `true` on pay dates. By default, pay dates are Fridays in the week where the pay period does not end.
- `days[].is_pay_period_end`: `true` on pay period ending dates.
- `days[].is_today`: `true` on the local date when the command ran.
- `pay_periods`: Pay periods touching the calendar display range, including `pay_date` and period totals.
- `pay_dates`: Pay dates in the calendar display range.
- `pay_period_end_dates`: Pay period ending dates in the calendar display range.
- `balance_as_of_today`: Balance-map payload for today.
- `projected_balance`: Year-end projected balance payload, including use-or-lose values.
- `automatic_accruals_posted`: Number of automatic annual/sick accrual transactions computed in memory before producing the month.
- `automatic_accruals_posted_through`: Calendar display end date used for automatic accrual posting.

The `UseOrLoseMonthReportGraphic` companion application consumes this payload directly. For compatibility with older `use-or-lose` executables, it can still calculate balances with separate `balance --json` calls when the enriched balance fields are missing.

### `activity --json`

Command:

```bash
use-or-lose activity --year 2026 --date 2026-03-10 --json
```

Success output when activity exists:

```json
{
  "year": 2026,
  "date": "2026-03-10",
  "activity": {
    "earned": {},
    "used": {
      "annual": 4.0
    },
    "net": {
      "annual": -4.0
    }
  },
  "has_activity": true
}
```

Success output when no activity exists:

```json
{
  "year": 2026,
  "date": "2026-03-11",
  "activity": {
    "earned": {},
    "used": {},
    "net": {}
  },
  "has_activity": false
}
```

In JSON mode, no-activity results exit with code `0`. In human-readable mode, the command prints a no-activity message and exits with code `0`.

Fields:

- `year`: Requested leave year.
- `date`: Requested date.
- `activity`: Daily activity object. Daily activity includes `earned`, `used`, and `net`.
- `has_activity`: Boolean flag indicating whether any activity map has entries.

### `validate --json`

Command:

```bash
use-or-lose validate --json
```

Success output with no issues:

```json
{
  "ok": true,
  "results": [
    {
      "file": "2026.json",
      "year": 2026,
      "ok": true,
      "issues": [],
      "applied": false
    }
  ]
}
```

Output with issues:

```json
{
  "ok": false,
  "results": [
    {
      "file": "2026.json",
      "year": 2026,
      "ok": false,
      "issues": [
        {
          "type": "date",
          "path": "transactions[0].date",
          "message": "Non-canonical date: 2026-3-10",
          "fix": {
            "date": "2026-03-10"
          }
        }
      ],
      "applied": false
    }
  ]
}
```

Fields:

- `ok`: `true` only when all checked leave-year files have no issues.
- `results`: One object per leave-year JSON file.
- `results[].file`: File name.
- `results[].year`: Leave year from the file name.
- `results[].ok`: `true` when that file has no issues.
- `results[].issues`: List of validation issues.
- `results[].issues[].type`: Issue category, such as `date`, `category`, `direction`, or `starting_balances`.
- `results[].issues[].path`: JSON path-like location of the issue.
- `results[].issues[].message`: Human-readable issue message.
- `results[].issues[].fix`: Suggested automatic fix when available.
- `results[].applied`: `true` when `--apply --json` wrote automatic fixes for that file.
- `results[].write_error`: Present only when applying fixes failed.

Exit behavior:

- Exits `0` when `ok` is `true`.
- Exits `2` when `ok` is `false`.
- In JSON mode, the command never prompts interactively. It applies fixes only when `--apply` is passed.

### `rollover --json`

`use-or-lose rollover --from-year 2026 --to-year 2027 --preview --json` returns the
same accounting preview as `init --from-year 2026 --year 2027 --preview --json`.
See [Creating a New Leave Year](#creating-a-new-leave-year) for preview fields,
category policies, dates, fingerprints, create-only apply and reconciliation.
The historical annual/sick summary fields remain available. `created_file` is
null and `created_transaction_ids` is empty during preview; apply fills them.

### Parsing Examples

Python example:

```python
import json
import subprocess

result = subprocess.run(
    [
        "use-or-lose",
        "balance",
        "--year",
        "2026",
        "--as-of",
        "2026-03-10",
        "--json",
    ],
    check=True,
    capture_output=True,
    text=True,
)

payload = json.loads(result.stdout)
annual_balance = payload["balances"]["annual"]
posted = payload["automatic_accruals_posted"]
```

Shell example:

```bash
use-or-lose balance --year 2026 --as-of 2026-03-10 --json | jq '.balances.annual'
```

Error-handling example:

```python
import json
import subprocess

result = subprocess.run(
    ["use-or-lose", "validate", "--json"],
    capture_output=True,
    text=True,
)

if result.stdout:
    payload = json.loads(result.stdout)
else:
    payload = None

if result.returncode == 0:
    print("valid")
elif result.returncode == 2 and payload is not None:
    for file_result in payload["results"]:
        for issue in file_result["issues"]:
            print(file_result["file"], issue["path"], issue["message"])
else:
    raise RuntimeError(result.stderr or result.stdout)
```
