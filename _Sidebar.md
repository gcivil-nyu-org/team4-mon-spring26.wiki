<html><head></head><body><h1>High Level Design</h1>
<h2>Epic: NYC Areawise Interactive Map</h2>
<p>This design covers the <strong>NYC Areawise Interactive Map</strong> epic — the primary entry point for all users of TenantGuard NYC. Through this epic, tenants, prospective renters, organizers, and journalists can visually explore NYC neighborhoods by housing risk, view 311 complaints, read tenant posts, and drill down to individual buildings.</p>
<h3>Why UML?</h3>
<p>We use <strong>sequence diagrams</strong> because they clearly capture the request-response flow between our frontend (Leaflet.js), Django backend, PostgreSQL database, and external NYC APIs — which is the core complexity of this epic. We also include a <strong>deployment diagram</strong> to show how components map to our AWS infrastructure. We chose not to use class diagrams at this stage since Django's ORM models serve as living class documentation.</p>
<hr>
<h2>Load Map with Heat Map (Stories #14, #15)</h2>
<p>When a user navigates to the map page, the system loads NYC area boundaries and pre-computed risk scores to render the heat map. Risk scores are computed <strong>nightly in batch</strong>, not on each request.</p>
<pre><code class="language-mermaid">sequenceDiagram
    actor User
    participant Browser as Browser (Leaflet.js)
    participant Django as Django Backend
    participant DB as PostgreSQL
    participant OSM as OpenStreetMap Tiles

    User-&gt;&gt;Browser: Navigate to /map
    Browser-&gt;&gt;Django: GET /api/map/areas/
    Django-&gt;&gt;DB: SELECT area_id, geojson, avg_risk_score FROM area_risk_cache
    DB--&gt;&gt;Django: Area boundaries + risk scores
    Django--&gt;&gt;Browser: JSON {areas: [{geojson, risk_score}, ...]}
    Browser-&gt;&gt;OSM: Request base map tiles
    OSM--&gt;&gt;Browser: Map tile images
    Browser-&gt;&gt;Browser: Render GeoJSON boundaries + heat map overlay
    Browser--&gt;&gt;User: Interactive map with color-coded risk areas
</code></pre>
<hr>
<h2>Search by Address (Story #20)</h2>
<p>User types an address; the system geocodes it via NYC Geoclient API and repositions the map to the matching area.</p>
<pre><code class="language-mermaid">sequenceDiagram
    actor User
    participant Browser as Browser (Leaflet.js)
    participant Django as Django Backend
    participant Geo as NYC Geoclient API
    participant DB as PostgreSQL

    User-&gt;&gt;Browser: Type address in search bar
    Browser-&gt;&gt;Django: GET /api/map/search/?q=123+Main+St+Brooklyn
    Django-&gt;&gt;Geo: Geocode address request
    Geo--&gt;&gt;Django: {lat, lng, borough, block, lot}
    Django-&gt;&gt;DB: SELECT area_id FROM buildings WHERE bbl = borough+block+lot
    DB--&gt;&gt;Django: area_id
    Django--&gt;&gt;Browser: {lat, lng, area_id, area_name}
    Browser-&gt;&gt;Browser: Pan + zoom map to coordinates, highlight area
    Browser--&gt;&gt;User: Map centered on searched location
</code></pre>
<hr>
<h2>Hover Over Area for Summary (Story #16)</h2>
<p>Hovering over an area shows a tooltip with the risk score and top issue. A 300ms debounce prevents excessive requests; responses are cached client-side per area.</p>
<pre><code class="language-mermaid">sequenceDiagram
    actor User
    participant Browser as Browser (Leaflet.js)
    participant Django as Django Backend
    participant DB as PostgreSQL

    User-&gt;&gt;Browser: Hover over area polygon
    Browser-&gt;&gt;Django: GET /api/map/areas/{area_id}/summary/
    Django-&gt;&gt;DB: SELECT avg_risk_score, total_buildings, open_violations_count, top_issue_category FROM area_risk_cache
    DB--&gt;&gt;Django: Summary data
    Django--&gt;&gt;Browser: {risk_score: 7.2, buildings: 47, open_violations: 312, top_issue: "Heat/Hot Water"}
    Browser-&gt;&gt;Browser: Render tooltip on hovered area
    Browser--&gt;&gt;User: Tooltip with risk score + issue summary
</code></pre>
<hr>
<h2>Click Area — View 311 Complaints &amp; Tenant Posts (Stories #17, #18)</h2>
<p>Clicking an area opens an info panel. 311 complaints are fetched <strong>real-time from NYC Open Data</strong> (SODA API) while tenant posts come from our local database. Both requests fire in <strong>parallel</strong>.</p>
<pre><code class="language-mermaid">sequenceDiagram
    actor User
    participant Browser as Browser (Leaflet.js)
    participant Django as Django Backend
    participant SODA as NYC Open Data SODA API
    participant DB as PostgreSQL

    User-&gt;&gt;Browser: Click on area polygon
    
    par Fetch 311 Complaints
        Browser-&gt;&gt;Django: GET /api/map/areas/{area_id}/complaints/
        Django-&gt;&gt;SODA: GET 311 complaints WHERE area = {area_id} AND date &gt; 90 days ago
        SODA--&gt;&gt;Django: [{complaint_type, date, status, address}, ...]
        Django--&gt;&gt;Browser: Complaints JSON
    and Fetch Tenant Posts
        Browser-&gt;&gt;Django: GET /api/map/areas/{area_id}/posts/
        Django-&gt;&gt;DB: SELECT * FROM posts WHERE area_id = {area_id} ORDER BY created_at DESC
        DB--&gt;&gt;Django: Tenant posts
        Django--&gt;&gt;Browser: Posts JSON
    end

    Browser-&gt;&gt;Browser: Render info panel with tabs: "311 Complaints" | "Tenant Posts"
    Browser--&gt;&gt;User: Info panel with area complaints and posts
</code></pre>
<hr>
<h2>Filter by Specific Building (Story #19)</h2>
<p>Within an area, the user can filter to see issues for a single building. Uses BBL (Borough-Block-Lot) as the identifier. Only the info panel updates — the map does not reload.</p>
<pre><code class="language-mermaid">sequenceDiagram
    actor User
    participant Browser as Browser (Leaflet.js)
    participant Django as Django Backend
    participant SODA as NYC Open Data SODA API
    participant DB as PostgreSQL

    User-&gt;&gt;Browser: Select building from dropdown
    
    par Fetch Building Complaints
        Browser-&gt;&gt;Django: GET /api/map/buildings/{bbl}/complaints/
        Django-&gt;&gt;SODA: GET 311 complaints WHERE bbl = {bbl}
        SODA--&gt;&gt;Django: Building-specific complaints
        Django--&gt;&gt;Browser: Filtered complaints JSON
    and Fetch Building Posts
        Browser-&gt;&gt;Django: GET /api/map/buildings/{bbl}/posts/
        Django-&gt;&gt;DB: SELECT * FROM posts WHERE bbl = {bbl}
        DB--&gt;&gt;Django: Building-specific posts
        Django--&gt;&gt;Browser: Filtered posts JSON
    end

    Browser-&gt;&gt;Browser: Update info panel with building-specific data
    Browser--&gt;&gt;User: Info panel showing issues for selected building only
</code></pre>
<hr>
<h2>Deployment Diagram</h2>
<p>Shows how TenantGuard NYC components are deployed on AWS infrastructure and how they connect to external NYC data services.</p>
<pre><code class="language-mermaid">graph TB
    subgraph "User Devices"
        A[Web Browser&lt;br/&gt;Leaflet.js + HTML/CSS/JS]
    end

    subgraph "AWS Elastic Beanstalk"
        B[Django 5.0.1&lt;br/&gt;Gunicorn WSGI Server]
        E[S3 Bucket&lt;br/&gt;Static Files + GeoJSON]
        F[Nightly Cron Job&lt;br/&gt;Data Ingestion + Score Computation]
    end

    subgraph "AWS RDS"
        G[(PostgreSQL&lt;br/&gt;buildings, posts, area_risk_cache,&lt;br/&gt;users, violations)]
    end

    subgraph "External Services"
        H[NYC Open Data SODA API&lt;br/&gt;311 Complaints, HPD Violations]
        I[NYC Geoclient API&lt;br/&gt;Address Geocoding]
        J[OpenStreetMap Tile Server]
    end

    A --&gt;|HTTPS| B
    A --&gt;|Static Assets| E
    A --&gt;|Map Tiles| J
    B --&gt;|SQL Queries| G
    B --&gt;|REST API| H
    B --&gt;|Geocode| I
    F --&gt;|Ingest Data| H
    F --&gt;|Update Scores| G
</code></pre>
<hr>
<h2>Story-to-Diagram Mapping</h2>

Story | Description | Diagram
-- | -- | --
#14 | Visual map of NYC with area boundaries | Load Map
#15 | Heat map of areas by severity score | Load Map (heat layer)
#16 | Hover over area for score + issue summary | Hover Summary
#17 | See tenant posts for an area | Click Area (Posts tab)
#18 | See 311 complaints for an area | Click Area (Complaints tab)
#19 | Filter issues by specific building | Filter by Building
#20 | Search by address to jump to area | Search by Address

</body></html>