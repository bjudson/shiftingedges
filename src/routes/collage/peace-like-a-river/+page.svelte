<script lang="ts">
  import CollageMeta from "../CollageMeta.svelte";
  import Section from "../Section.svelte";


  import bettyblue from "$lib/img/betty-blue.jpg";

  const title = "peace like a river";
  const description =
    "My whole life has been an effort to tear myself away from male desire";
</script>

<CollageMeta {title} {description} imgSrc={bettyblue} />

<Section>
  <figure>
    <a href="https://www.youtube.com/watch?v=74XLgWZ79VI">
      <enhanced:img
        src="$lib/img/betty-blue.jpg"
        alt="A woman, clothed, floating in a river looking up."
      />
    </a>
    <figcaption>Betty Blue</figcaption>
  </figure>

  <p>
    My whole life has been an effort to tear myself away from male desire, in
    other words, from <a
      href="https://www.google.com/books/edition/Getting_Lost/vlxTEAAAQBAJ"
      >my own desire</a
    >. In '63, I repeated to myself these words from the Bible: “And I will
    extend peace to her like a river,” not even knowing that these words
    referred to my desire, sperm flowing over me like a river.
  </p>

  <aside>Discipline of following desires, <em>always</em> 
    <a href="https://archive.org/details/earthhouseholdte0000snyd">doing what you want to do</a>, is hardest. 
    It presupposes self-knowledge of motives, a careful balance of free action and 
    sense of where the cultural taboos lay—knowing whether a particular "desire" is 
    instinctive, cultural, personal, a product of thought, contemplation, or the 
    unconscious. Blake: if the doors of perception were cleansed, everything would 
    appear to man as it is, infinite. For man has closed himself up, 'til all he sees 
    is through narrow chinks of his caverns. Ah.
  </aside>

  <figure>
    <a href="https://www.printedmatter.org/catalog/50543/">
      <enhanced:img
        src="$lib/img/picabia-erotic.webp"
        alt="A drawing of a woman ecstatically holding a penis, which has a line coming out of it which swirls around a smaller woman."
      />
    </a>
    <figcaption>Untitled erotic drawing</figcaption>
  </figure>
</Section>
