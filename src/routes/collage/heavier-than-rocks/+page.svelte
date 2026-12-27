<script lang="ts">
  import CollageMeta from "../CollageMeta.svelte";
  import Section from "../Section.svelte";

  import pakValleysTrip from "$lib/img/pak-valleys-trip.webp";

  const title = "heavier than rocks";
  const description = "Paris changes! but naught in my melancholy has stirred!";
</script>

<CollageMeta {title} {description} imgSrc={pakValleysTrip} />

<Section>
  <figure>
    <a
      href="https://www.art-it.asia/en/u/admin_ed_itv_e/fg8r1cnx4sowvqz0pebc/"
      title="Pak Sheung-chuen, Valleys Trip"
    >
      <enhanced:img
        alt="An open book with a row of photographs running across both pages: a person standing on a street in front of a pale wall, a train platform that curves into the gutter of the book, and two people standing beside a parked truck. Below is a caption in Chinese, dated 2007.3.2, Oyamanishi-cho, Itabashi-ku."
        src="$lib/img/pak-valleys-trip.webp"
      />
    </a>
    <figcaption>Valleys Trip</figcaption>
  </figure>

  <p>
    Paris changes! but naught in my melancholy<br />
    Has stirred! New palaces, scaffolding, blocks of stone,<br />
    Old quarters, all become for me an allegory,<br />
    And my dear memories are
    <a href="https://fleursdumal.org/poem/220">heavier than rocks</a>.
  </p>

  <aside>
    <p>
      Grafton street gay with housed awnings <a
        href="https://www.joyceproject.com/8">lured his senses</a
      >. Muslin prints, silkdames and dowagers jingle of harnesses, hoofthuds
      lowringing in the baking causeway. Thick feet that woman has in the white
      stockings. Hope the rain mucks them up on her. Countrybred chawbacon. All
      the beef to the heels were in. Always gives a woman clumsy feet. Molly
      looks out of plumb.
    </p>
  </aside>

  <figure>
    <a
      href="https://www.criterion.com/films/244-cleo-from-5-to-7"
      title="Cléo from 5 to 7, Agnès Varda"
    >
      <enhanced:img
        alt="Black and white film still of a blonde woman in a dark jacket and full skirt walking alone across a wide Paris street. Behind her are a white car, a motorbike, and crowds of pedestrians outside a café called La Liberté."
        src="$lib/img/cleo-from-5-to-7.webp"
      />
    </a>
    <figcaption>Cléo from 5 to 7</figcaption>
  </figure>
</Section>
