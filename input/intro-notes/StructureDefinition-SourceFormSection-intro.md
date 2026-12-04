The initial description for this template.

<details>
<summary style="display: list-item; cursor: pointer;">Example: Source Form Section from <a href="Binary-ex-PersonalACPDocument-1.html">Person-Authored Advance Directive Example 1</a></summary>
{% capture example_doc %}{% include Binary-ex-PersonalACPDocument-1-xml-html.xhtml %}{% endcapture %}
{% assign example_frag = example_doc | split: 'fragment-start:SourceFormSection-1 --&gt;' | last | split: '#StructuredBody.component">component</a>&gt;' | first | split: '&lt;/<a href="' | pop | join: '&lt;/<a href="' %}
<pre class="xml" style="white-space: pre; word-break: normal; word-wrap: normal; overflow-x: auto;"><code style="white-space: pre;">{{ example_frag }}</code></pre>
</details>

<details>
<summary style="display: list-item; cursor: pointer;">Example: Source Form Section from <a href="Binary-ex-PersonalACPDocument-2.html">Person-Authored Advance Directive Example 2</a></summary>
{% capture example_doc %}{% include Binary-ex-PersonalACPDocument-2-xml-html.xhtml %}{% endcapture %}
{% assign example_frag = example_doc | split: 'fragment-start:SourceFormSection-1 --&gt;' | last | split: '#StructuredBody.component">component</a>&gt;' | first | split: '&lt;/<a href="' | pop | join: '&lt;/<a href="' %}
<pre class="xml" style="white-space: pre; word-break: normal; word-wrap: normal; overflow-x: auto;"><code style="white-space: pre;">{{ example_frag }}</code></pre>
</details>

<details>
<summary style="display: list-item; cursor: pointer;">Example: Source Form Section from <a href="Binary-ex-PortableMedicalOrdersDocument-1.html">Provider-Authored Advance Directive Example 1</a></summary>
{% capture example_doc %}{% include Binary-ex-PortableMedicalOrdersDocument-1-xml-html.xhtml %}{% endcapture %}
{% assign example_frag = example_doc | split: 'fragment-start:SourceFormSection-1 --&gt;' | last | split: '#StructuredBody.component">component</a>&gt;' | first | split: '&lt;/<a href="' | pop | join: '&lt;/<a href="' %}
<pre class="xml" style="white-space: pre; word-break: normal; word-wrap: normal; overflow-x: auto;"><code style="white-space: pre;">{{ example_frag }}</code></pre>
</details>