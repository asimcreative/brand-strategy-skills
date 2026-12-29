---
name: name-availability-check
description: Screens shortlisted brand or business names for obvious conflicts before money is spent, covering web search, official trademark registers by class, company registers, domain names, social handles, app stores, and meaning or sound in each target language, with a red, amber or green result per name. It is a first screen, not legal clearance. Use when someone asks "is this name taken", "can I use this brand name", "is this name trademarked", "trademark search for my business name", "domain and handle check", or has a shortlist from a naming session.
license: MIT
---

# Brand Name Availability Check (Trademark, Domain, Handles)

This is a first screen, not legal clearance. Its job is to knock out names with clear problems early, cheaply, so the user only pays a professional to clear the few that survive. Tell the user that at the start, and repeat it in the result. Trademark law, register databases and company-naming rules differ by country and change over time; always send the user to the official source for their country.

## What to ask first

- The shortlist, with how each name is spelled and said.
- Countries where the name will be used now and soon.
- What goods or services the name will cover. Trademark conflicts depend on the type of goods and services, not just the word.
- Whether the user needs a specific web address ending, and which social platforms matter.
- Whether they will form a company with this name, which brings the business register into play.

## Checks, in order

Stop checking a name as soon as it fails badly. Do not waste effort on a dead name.

**1. Plain web search.** Search the name alone and with the category word. Look at the first pages of results. A business in the same field using it is a red flag even if it has no registered trademark, because in many countries use alone can create rights, while others give priority mainly to whoever files first. Find out which applies in each target country.

**2. Trademark registers.** Point the user to the official national trademark office search for each target country, and any regional or international register that covers it. A multi-country database such as the one run by the World Intellectual Property Organization is a useful first pass, but it may not hold every national record, so still search each national office. Search:
- the exact name,
- similar spellings and sounds (swap letters that sound alike, add or drop a letter, plural form),
- the name split into parts if it is a compound,
- in the classes that fit the user's goods and services. Most offices group goods and services using the international Nice Classification; use the office's own guidance to pick the classes, and also check related classes (for example clothing and the retail sale of clothing sit in different classes).

Check status: live, pending, or dead. A pending application can still block. Record what you find with the register name, the date and the mark's number. If you cannot access a register, say so and list it for the user to check.

**3. Business register.** In countries where the user will form a company, check the official company register for the same or near-identical names. Rules on how close is too close vary.

**4. Web address.** Check whether the main address is free, and for sale or parked. A parked address can sometimes be bought, but the price is unknown until asked. Note common typos of the name.

**5. Social handles and app stores.** Check the platforms the user named. Note if the handle is taken by an inactive account; reclaiming it is not guaranteed. Search app stores if the product is an app.

**6. Language and culture.** For every target language, check meaning, slang, and how it sounds. Online dictionaries are a first step; a native speaker is the real check. Also check how the name reads with no spaces in a web address, since joined words can form other words.

## Grading

| Result | Meaning | Typical reasons |
| --- | --- | --- |
| Red | Drop it | Same or very similar live mark in the same field; existing business in the same field using it; bad meaning in a target language |
| Amber | Needs professional review or a workaround | Similar mark in a nearby field; main web address taken but variants free; key handle taken by an inactive account |
| Green | No obvious conflict found in this screen | Nothing relevant in the searches above |

Green does not mean safe. It means nothing obvious turned up in a quick screen.

## Report format

```text
NAME: <name>          RESULT: amber
Searched on: <date>   Countries: <list>   Goods/services: <short description>
Web search:   two unrelated businesses abroad, different field
Trademarks:   <register>: similar mark, <status>, nearby class -> needs review
Company reg:  no match found
Web address:  main taken (parked); <variant> free
Handles:      platform A free; platform B taken, last post long ago
Language:     no issues found in <languages>; native speaker check still needed
Next step:    ask a trademark professional about the similar mark
```

## Mistakes to warn about

- Thinking a free web address means the name is free. They are separate systems.
- Thinking a company registration gives trademark rights. In many countries it does not.
- Checking only the exact spelling. Conflicts are usually about similar sound and meaning.
- Checking only the home country when the product sells online across borders.
- Announcing a favourite name in public before it is cleared and the key web address is secured.

## Before anything is bought or filed

Recommend that the user takes the green and amber names to a qualified trademark attorney or agent in their main market for a full clearance search before they invest in a logo, signage or packaging. Do not buy web addresses, register handles, form companies or file trademark applications on the user's behalf. Each costs money or creates a public record, so only act if the user explicitly asks and confirms the exact details.
