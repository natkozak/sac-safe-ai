---
layout: default
---

- There should be an **AI safety community** in Sacramento
- This community should:
  - Have **regular social events**
  - Be **run by locals**: people living in and around the Sacramento area
  - Maintain a **pingable network** of people interested in contributing to broader AI safety work in Sacramento (locals and nonlocals)

## [Upcoming events]({{ site.luma_url }})

<a class="follow-button" href="{{ site.luma_url }}" target="_blank" rel="noopener">Follow on Luma</a> to get new events and updates by email.

<iframe class="luma-calendar" src="https://luma.com/embed/calendar/{{ site.luma_calendar_id }}/events" title="SAC-SAI upcoming events" loading="lazy" allowfullscreen></iframe>

{% if site.mailing_list_action != "" %}
## Mailing list

Get notified about local AI safety events.

<form class="mailing-list" action="{{ site.mailing_list_action }}" method="POST">
<p><label>Name<br><input type="text" name="name" autocomplete="name" required></label></p>
<p><label>Email<br><input type="email" name="email" autocomplete="email" required></label></p>
<p><label>Zip code<br><input type="text" name="zip" autocomplete="postal-code" inputmode="numeric" pattern="[0-9]{5}" maxlength="5" title="5-digit zip code" required></label></p>
<p><button type="submit">Sign up</button></p>
</form>
{% endif %}
