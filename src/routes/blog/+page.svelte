<script>
    let { data } = $props();

    let searchQuery = $state("");
    let selectedCategory = $state("Todas");

    // Extract unique categories reactively
    let categories = $derived([
        "Todas",
        ...new Set(data.posts.map((post) => post.category)),
    ]);

    // Filter posts reactively
    let filteredPosts = $derived(
        data.posts.filter((post) => {
            const matchQuery =
                post.title.toLowerCase().includes(searchQuery.toLowerCase()) ||
                post.description
                    .toLowerCase()
                    .includes(searchQuery.toLowerCase());
            const matchCategory =
                selectedCategory === "Todas" ||
                post.category === selectedCategory;
            return matchQuery && matchCategory;
        }),
    );
</script>

<div class="layout-container">
    <section>
        <h2 class="section-title">Blog</h2>
        <div class="search-section card">
            <h3>Búsqueda por texto:</h3>

            <input
                type="text"
                placeholder="Buscar palabras clave..."
                bind:value={searchQuery}
                class="input-field"
            />
        </div>

        <div class="grid">
            {#each filteredPosts as post}
                <a href={`/blog/${post.slug}`} class="card card-link">
                    <img class="blog-image" src={post.image} alt={post.title} />
                    <h3 class="post-title">{post.title}</h3>
                    <div class="text-accent">{post.category}</div>
                    <p>{post.description}</p>
                </a>
            {/each}
        </div>
    </section>
</div>

<style>
    .layout-container {
        max-width: 1200px;
        margin: 0 auto;
        padding: 0 2rem;
    }

    .input-field {
        flex: 1;
        width: 100%;
        padding: 0.5rem;
        border: 1px solid #2a2829;
        border-radius: 4px;
    }
    .card-link {
        text-decoration: none;
    }

    .search-section {
        margin: 4rem 0rem;
    }

    .blog-image {
        display: block;
        width: calc(100% + 8rem);
        max-width: none;
        margin: -2rem -4rem 1.2rem -4rem;
        height: auto;
    }
</style>
