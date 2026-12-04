The initial description for this template.

<details>
<summary style="display: list-item; cursor: pointer;">Example: Agent Appointment Part of the ADI Healthcare Agent Consent Entry (1 of 2) from <a href="Binary-ex-PersonalACPDocument-1.html">Person-Authored Advance Directive Example 1</a></summary>
{% capture example_doc %}{% include Binary-ex-PersonalACPDocument-1-xml-html.xhtml %}{% endcapture %}
{% assign example_frag = example_doc | split: 'fragment-start:AgentAppointmentPart-1 --&gt;' | last | split: '#Act.entryRelationship">entryRelationship</a>&gt;' | first | split: '&lt;/<a href="' | pop | join: '&lt;/<a href="' %}
<pre class="xml" style="white-space: pre; word-break: normal; word-wrap: normal; overflow-x: auto;"><code style="white-space: pre;">{{ example_frag }}</code></pre>
</details>

<details>
<summary style="display: list-item; cursor: pointer;">Example: Agent Appointment Part of the ADI Healthcare Agent Consent Entry (2 of 2) from <a href="Binary-ex-PersonalACPDocument-1.html">Person-Authored Advance Directive Example 1</a></summary>
{% capture example_doc %}{% include Binary-ex-PersonalACPDocument-1-xml-html.xhtml %}{% endcapture %}
{% assign example_frag = example_doc | split: 'fragment-start:AgentAppointmentPart-2 --&gt;' | last | split: '#Act.entryRelationship">entryRelationship</a>&gt;' | first | split: '&lt;/<a href="' | pop | join: '&lt;/<a href="' %}
<pre class="xml" style="white-space: pre; word-break: normal; word-wrap: normal; overflow-x: auto;"><code style="white-space: pre;">{{ example_frag }}</code></pre>
</details>
