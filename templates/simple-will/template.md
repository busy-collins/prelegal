# Last Will and Testament of {{testator_name}}

I, **{{testator_name}}**, residing at {{testator_address}}, being of sound
mind and memory, and not acting under duress, menace, fraud, or the undue
influence of any person, do hereby make, publish, and declare this to be my
Last Will and Testament (this "**Will**"), and I hereby revoke all prior
wills and codicils I have previously made.

## Article I — Family

I am currently {{marital_status}}{{#if has_spouse}}, and my spouse is
{{spouse_name}}{{/if}}.

{{#if has_children}}
I have the following child(ren): {{children_names}}. Any reference in this
Will to "my children" includes the foregoing and any child later born to or
legally adopted by me.
{{/if}}
{{#if no_children}}
I have no children, living or deceased.
{{/if}}

## Article II — Payment of debts and expenses

I direct my Personal Representative (defined below) to pay from my estate, as
soon as practicable, my legally enforceable debts, the expenses of my last
illness, my funeral and burial or cremation expenses, and the costs of
administering my estate.

## Article III — Specific bequests

I make the following specific bequests:

{{specific_bequests}}

If any beneficiary named in this Article does not survive me by thirty (30)
days, the bequest to that beneficiary shall lapse and become part of my
residuary estate.

## Article IV — Residuary estate

I give, devise, and bequeath all of the rest, residue, and remainder of my
property, of whatever kind and wherever located, after the payment of debts,
expenses, and the specific bequests above (my "**Residuary Estate**"), to
{{residuary_beneficiary_designation}}.

If no person designated above survives me by thirty (30) days, my Residuary
Estate shall be distributed to {{residuary_alternate_designation}}.

## Article V — Personal Representative

I appoint **{{personal_representative_name}}**, of {{personal_representative_address}},
as the Personal Representative of this Will. If {{personal_representative_name}}
is unable or unwilling to serve, I appoint
**{{alternate_personal_representative_name}}** as successor Personal
Representative.

I direct that my Personal Representative shall serve {{bond_requirement}}
and shall have all powers conferred by the laws of {{governing_law_state}},
including, without limitation, the power to sell, lease, exchange, and
distribute estate property in kind or in cash, in such manner as the
Personal Representative deems advisable.

{{#if has_minor_children}}
## Article VI — Guardian for minor children

If at the time of my death I have any child who is a minor and there is no
surviving parent able and willing to serve as guardian, I appoint
**{{guardian_name}}**, of {{guardian_address}}, as guardian of the person
and estate of my minor child(ren). If {{guardian_name}} is unable or
unwilling to serve, I appoint **{{alternate_guardian_name}}** as successor
guardian.
{{/if}}

## Article VII — Governing law

This Will shall be construed and administered in accordance with the laws of
{{governing_law_state}}.

---

**IN WITNESS WHEREOF**, I have signed this Will, consisting of these pages,
on **{{execution_date}}**, at {{execution_city}}, {{governing_law_state}}.

Signature of Testator: ____________________________
{{testator_name}}

## Witness Attestation

The foregoing instrument was on the date last above written signed,
published, and declared by the Testator as the Testator's Last Will and
Testament, in our presence, and we, at the Testator's request and in the
Testator's presence, and in the presence of each other, have hereunto
subscribed our names as witnesses.

Witness 1:
Signature: ____________________________
Name: {{witness_1_name}}
Address: {{witness_1_address}}

Witness 2:
Signature: ____________________________
Name: {{witness_2_name}}
Address: {{witness_2_address}}

> **Note**: Will execution requirements vary by jurisdiction. Many U.S.
> states require two witnesses; some accept self-proving affidavits before a
> notary. This template should be reviewed and adapted to the specific
> requirements of {{governing_law_state}} before execution.
