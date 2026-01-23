<script lang="ts">
  import CollageMeta from "../CollageMeta.svelte";
  import Section from "../Section.svelte";

  import yvesKleinLeap from "$lib/img/yves-klein-leap.webp";

  const title = "verge of a leap";
  const description = "I was interested only in the picture of her in my mind";
</script>

<CollageMeta {title} {description} imgSrc={yvesKleinLeap} />

<Section>
  <figure>
    <a
      href="https://www.metmuseum.org/art/collection/search/190018535"
      title="Yves Klein, Leap into the Void"
    >
      <enhanced:img
        alt="Black and white photograph of a man in mid-air leaping from a building wall over an empty street, arms outstretched"
        src="$lib/img/yves-klein-leap.webp"
      /></a
    >
    <figcaption>Leap into the Void</figcaption>
  </figure>

  <p>
    During the years when I found it necessary to revise the circuitry of my
    mind I discovered that I was no longer interested in whether the woman on
    the ledge outside the window on the sixteenth floor jumped or did not jump,
    or in why. I was interested only in <a
      href="https://www.filmcomment.com/blog/all-connections-were-equally-meaningful-didions-los-angeles-and-the-nonfiction-form/"
      >the picture of her in my mind</a
    >: her hair incandescent in the flood-lights, her bare toes curled inward on
    the stone ledge.
  </p>

  <aside>
    The next evening I went to the Königstädter Theater. The only repetition was
    the impossibility of a repetition. Unter den Linden was unbearably dusty;
    every attempt to mingle with people and thus take a human bath was extremely
    disappointing. No matter how I turned and shifted, all was futile. The
    little dancer who last time had enchanted me with her gracefulness, who, so
    to speak, was on the <a
      href="https://hiw.kuleuven.be/hua/events/hom-seminar/Kierkegaard1"
      >verge of a leap</a
    >, had already made the leap.
  </aside>

  <figure>
    <a
      href="https://www.youtube.com/watch?v=OSCgjFa2frw"
      title="Vertigo, Alfred Hitchcock"
    >
      <enhanced:img
        alt="A man standing on the ledge of a bell tower looking down, an arched opening behind him"
        src="$lib/img/vertigo-hitchcock.webp"
      />
    </a>
    <figcaption>Judy jumps from the tower</figcaption>
  </figure>
</Section>
