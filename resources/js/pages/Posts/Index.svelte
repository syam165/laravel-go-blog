<script lang="ts">
  import { Link } from '@inertiajs/svelte'

  type Post = { id: number; title: string; slug: string }
  let { posts = [] }: { posts: Post[] } = $props()
</script>

<h1>Berita Terbaru</h1>

{#each posts as post (post.id)}
  <h2><Link href={`/posts/${post.slug}`}>{post.title}</Link></h2>
{:else}
  <p>Belum ada berita.</p>
{/each}