<script lang="ts" module>
  export type CarouselOptions = {
    height: number | undefined;
  };

  export type CarouselImage = {
    readonly identifier: string;
    readonly url: string;
    readonly description: string;
  };
</script>

<script lang="ts" generics="Image extends CarouselImage">
  import { untrack } from 'svelte';
  import Swiper from 'swiper';
  import { Keyboard, Mousewheel } from 'swiper/modules';
  import 'swiper/css';
    import { nextObject, prevObject } from '@ampatspell/base/utils/array';

  let {
    images,
    selected,
    options,
    onSelect,
  }: {
    images: Image[];
    selected: Image | undefined;
    options: CarouselOptions;
    onSelect: (file: Image) => void;
  } = $props();

  let height = $derived(options.height);
  let hasDescription = $derived(images.some((i) => i.description?.length > 0));

  let element = $state<HTMLElement>();

  let position = $state<'prev' | 'next'>();
  let quiet = $state(false);
  let onkeydown = () => (quiet = true);
  let onmousemove = (e: MouseEvent) => {
    quiet = false;
    if (element) {
      const rect = element.getBoundingClientRect();
      let x = e.clientX;
      if (x > rect.width / 2) {
        position = 'next';
      } else {
        position = 'prev';
      }
    }
  };

  let swiper: Swiper | undefined;

  $effect(() => {
    // eslint-disable-next-line @typescript-eslint/no-unused-expressions
    selected;
    untrack(() => {
      if (swiper) {
        if (selected) {
          let idx = images.indexOf(selected);
          if (idx !== swiper.realIndex) {
            swiper.slideTo(idx, 0);
          }
        }
      }
    });
  });

  $effect(() => {
    if (element) {
      let initialSlide = untrack(() => {
        if (selected) {
          return images.indexOf(selected);
        }
      });
      let instance = new Swiper(element, {
        modules: [Keyboard, Mousewheel],
        initialSlide,
        mousewheel: {
          forceToAxis: true,
        },
        keyboard: {
          enabled: true,
        },
      });
      instance.on('slideChangeTransitionStart', () => {
        quiet = true;
      });
      instance.on('slideChangeTransitionEnd', () => {
        let index = instance.realIndex;
        let image = images[index];
        if (image && image !== selected) {
          onSelect(image);
        }
      });
      swiper = instance;
      return () => {
        instance.destroy();
        swiper = undefined;
      };
    }
  });

  let onclick = () => {
    let image;
    if (position === 'next') {
      image = nextObject(images, selected);
    } else if (position === 'prev') {
      image = prevObject(images, selected);
    }
    quiet = true;
    if (image) {
      onSelect(image);
    }
  };
</script>

<svelte:window {onkeydown} {onmousemove} />

<!-- svelte-ignore a11y_no_static_element_interactions -->
<!-- svelte-ignore a11y_click_events_have_key_events -->
<div class="carousel" class:quiet style:--height="{height}px">
  <div class={['swiper', `position-${position}`]} bind:this={element} {onclick}>
    <div class="swiper-wrapper">
      {#each images as image (image.identifier)}
        <div class="swiper-slide">
          <div class="image" style:--url="url({image.url})"></div>

          {#if hasDescription}
            <div class="description">{image.description}</div>
          {/if}
        </div>
      {/each}
    </div>
  </div>
</div>

<style lang="scss">
  .carousel {
    position: relative;
    height: var(--height);
    > .swiper {
      height: 100%;
      > .swiper-wrapper {
        > .swiper-slide {
          display: flex;
          flex-direction: column;
          > .image {
            flex: 1;
            background-image: var(--url);
            background-position: center center;
            background-repeat: no-repeat;
            background-size: contain;
          }
          
          > .description {
            font-size: 14px;
            padding: 20px 30px 2px 30px;
            text-align: center;
            width: 100%;

            @media (min-width: 900px) {
              box-sizing: border-box;
              min-height: 36px;
              overflow: hidden;
              text-overflow: ellipsis;
              white-space: nowrap;
            }

            @media (max-width: 900px) {
              bottom: 0;
              position: absolute;
            }
          }
        }
      }
      &.position-prev {
        cursor:
          url('./lucide--chevron-left.svg') 13 16,
          auto;
      }
      &.position-next {
        cursor:
          url('./lucide--chevron-right.svg') 20 16,
          auto;
      }
    }
    &.quiet {
      > .swiper {
        cursor: none;
      }
    }
  }
</style>
