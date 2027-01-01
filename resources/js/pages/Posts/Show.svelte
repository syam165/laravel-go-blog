<script lang="ts">
  import { Link } from '@inertiajs/svelte'

  type Post = { title: string; body: string }
  let { post }: { post: Post } = $props()
</script>

<Link href="/posts">← Kembali</Link>
<h1>{post.title}</h1>
<p style="white-space: pre-line">{post.body}</p>