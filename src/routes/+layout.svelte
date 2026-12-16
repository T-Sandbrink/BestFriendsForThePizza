<script>
    import Header from "$lib/header/Header.svelte";
    import Footer from "$lib/footer/Footer.svelte";
</script>

<main
        class="bg-backgroundLight flex min-h-screen w-full justify-center text-black "
>
    <div class="flex w-[98%] max-w-[1800px] flex-col content-center items-stretch">
        <Header />
        <div class="flex w-[80%] flex-col">
            <slot />
        </div>
        <Footer />
    </div>
</main>
