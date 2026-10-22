<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Data Model</h1>
<p>The database is created and kept in sync by Hibernate (<code>spring.jpa.hibernate.ddl-auto=update</code>) from the JPA entities of the project.</p>
<h2>Entity–relationship diagram</h2>
&lt;!-- Replace this block with the draw.io export: ![ER diagram](images/er-diagram.png) --&gt;
<pre><code class="language-mermaid">erDiagram
    NURSE {
        int id PK
        string name
        string user
        string password
    }
</code></pre>
<blockquote>
<p>Add the remaining entities and relationships once the conceptual model is final.</p>
</blockquote>
<h2>Entities</h2>
<h3><code>Nurse</code></h3>
<p>Nurse registered in the hospital.</p>

Attribute | Type | Description
-- | -- | --
id | Integer / Long | Primary key
name | String | Nurse's name
user | String | Username used to log in
password | String | Password used to log in

</body></html><!--EndFragment-->
</body>
</html>