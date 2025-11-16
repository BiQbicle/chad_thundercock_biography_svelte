<script>
    import Untitled from '$lib/assets/Untitled.jpg';
    let showBio = false;
</script>

<div style="display:flex; justify-content:space-between; align-items:flex-start; padding:20px;">
  <div>
    <button 
        onclick={() => showBio = !showBio} 
        style="padding:12px 24px; border:none; border-radius:8px; cursor:pointer; background-color: white; color:red; font-family:'Times New Roman'"
    >
        Dont click or thudnercock shall appear!
    </button>

    {#if showBio}
      <div style="margin-top:16px; padding:12px; border:2px solid black; border-radius:8px; background-color:blue; max-width:400px;">
        Chad Thundercock is a mythical man of unmatched charisma, rumored to lift weights heavier than your problems and rock
        sunglasses indoors. He enjoys long walks on server racks and code that just works the first time. Also his bodycams off most of the time so may Allah help u if u encounter him lmao
      </div>
    {/if}

    <img 
        src="{Untitled}" 
        alt="Chad Thundercock" 
        style="width:200px; border:2px solid black; border-radius:8px; margin-top:16px;"
    >
  </div>

  <div>
    <a href="/about">
      <button 
          style="padding:12px 24px; border:none; border-radius:8px; cursor:pointer; background-color:lime; color:black;"
      >
        Go to About
      </button>
    </a>
  </div>
</div>
