<script setup></script>

<template>
  <div class="flex bg-black">
    <div class="ms-auto mr-4">
      <ul class="py-3 text-base text-white flex gap-4">
        <li>Contact Us</li>
        <li>Donate</li>
        <li>Sign In</li>
      </ul>
    </div>
  </div>

  <!-- Hero -->
  <div class="">
    <div
      class="h-[100vh] md:h-[150vh] flex flex-col bg-[url('https://images.unsplash.com/photo-1642009071428-119813340e22?q=80&w=987&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D')] bg-cover bg-center bg-no-repeat"
    >
      <div class="mt-12 absolute inset-0 h-[100vh] md:h-[150vh] bg-black/50"></div>
      <!-- ========== HEADER ========== -->
      <header
        class="top-0 inset-x-0 flex flex-wrap mt-6 md:justify-start md:flex-nowrap z-50 w-full before:absolute before:inset-0 before:max-w-5xl before:mx-2 lg:before:mx-auto before:rounded-md before:bg-transparent"
      >
        <nav
          class="relative max-w-[100vw] w-full flex flex-wrap md:flex-nowrap basis-full items-center justify-between py-2 ps-5 pe-2 md:py-0 mx-2 lg:mx-auto"
        >
          <div class="flex items-center">
            <!-- Logo -->
            <img src="/src/assets/img/logo.png" alt="arrow" class="w-13 h-13 mr-3" />

            <!-- End Logo -->

            <div class="ms-1 sm:ms-2"></div>
          </div>

          <!-- Button Group -->
          <div
            class="md:order-3 flex items-center gap-x-3"
            onclick="document.getElementById('menu').classList.toggle('hidden')"
          >
            <div class="md:hidden">
              <button
                type="button"
                class="hs-collapse-toggle size-9 flex justify-center items-center text-sm font-semibold rounded-full bg-neutral-800 text-white disabled:opacity-50 disabled:pointer-events-none"
                id="hs-navbar-floating-dark-collapse"
                aria-expanded="false"
                aria-controls="hs-navbar-floating-dark"
                aria-label="Toggle navigation"
                data-hs-collapse="#hs-navbar-floating-dark"
              >
                <svg
                  class="hs-collapse-open:hidden shrink-0 size-4"
                  xmlns="http://www.w3.org/2000/svg"
                  width="24"
                  height="24"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <line x1="3" x2="21" y1="6" y2="6" />
                  <line x1="3" x2="21" y1="12" y2="12" />
                  <line x1="3" x2="21" y1="18" y2="18" />
                </svg>
                <svg
                  class="hs-collapse-open:block hidden shrink-0 size-4"
                  xmlns="http://www.w3.org/2000/svg"
                  width="24"
                  height="24"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="M18 6 6 18" />
                  <path d="m6 6 12 12" />
                </svg>
              </button>
            </div>
          </div>
          <!-- End Button Group -->

          <!-- Collapse -->
          <div
            id="menu"
            class="hs-collapse hidden overflow-hidden transition-all duration-300 basis-full grow ms-auto md:block"
            aria-labelledby="hs-navbar-floating-dark-collapse"
          >
            <div
              class="flex flex-col md:flex-row font-semibold md:items-center md:justify-end gap-y-3 py-2 md:py-0 md:ps-7"
            >
              <NuxtLink
                class="pe-3 ps-px sm:px-3 md:py-4 inline-flex text-xs lg:text-base text-white hover:text-neutral-300 focus:outline-hidden focus:text-neutral-300"
                href="/"
                aria-current="page"
                >WHO WE ARE
                <svg
                  class="hover:rotate-180 size-3 ml-2 mt-1.5"
                  xmlns="http://www.w3.org/2000/svg"
                  width="24"
                  height="24"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="m6 9 6 6 6-6" /></svg
              ></NuxtLink>
              <NuxtLink
                class="pe-3 ps-px sm:px-3 md:py-4 inline-flex text-xs lg:text-base text-white hover:text-neutral-300 focus:outline-hidden focus:text-neutral-300"
                href="/about"
                >CONFERENCES
                <svg
                  class="hover:rotate-180 size-3 ml-2 mt-1.5"
                  xmlns="http://www.w3.org/2000/svg"
                  width="24"
                  height="24"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="m6 9 6 6 6-6" /></svg
              ></NuxtLink>
              <NuxtLink
                class="pe-3 ps-px sm:px-3 md:py-4 inline-flex text-xs lg:text-base text-white hover:text-neutral-300 focus:outline-hidden focus:text-neutral-300"
                href="/services"
                >MEMBERSHIP
                <svg
                  class="hover:rotate-180 size-3 ml-2 mt-1.5"
                  xmlns="http://www.w3.org/2000/svg"
                  width="24"
                  height="24"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="m6 9 6 6 6-6" /></svg
              ></NuxtLink>
              <NuxtLink
                class="pe-3 ps-px sm:px-3 md:py-4 inline-flex text-xs lg:text-base text-white hover:text-neutral-300 focus:outline-hidden focus:text-neutral-300"
                href="/ndis"
                >DISCUSSIONS
                <svg
                  class="hover:rotate-180 size-3 ml-2 mt-1.5"
                  xmlns="http://www.w3.org/2000/svg"
                  width="24"
                  height="24"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="m6 9 6 6 6-6" /></svg
              ></NuxtLink>
              <NuxtLink
                class="pe-3 ps-px sm:px-3 md:py-4 inline-flex text-xs lg:text-base text-white hover:text-neutral-300 focus:outline-hidden focus:text-neutral-300"
                href="/accomodations"
                >MEDIA CENTER
                <svg
                  class="hover:rotate-180 size-3 ml-2 mt-1.5"
                  xmlns="http://www.w3.org/2000/svg"
                  width="24"
                  height="24"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="m6 9 6 6 6-6" /></svg
              ></NuxtLink>
              <NuxtLink
                class="pe-3 ps-px sm:px-3 md:py-4 text-xs lg:text-base inline-flex text-white hover:text-neutral-300 focus:outline-hidden focus:text-neutral-300"
                href="/accomodations"
                >SUPPORT
                <svg
                  class="hover:rotate-180 size-3 ml-2 mt-1.5"
                  xmlns="http://www.w3.org/2000/svg"
                  width="24"
                  height="24"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="m6 9 6 6 6-6" /></svg
              ></NuxtLink>
              <div class="md:ps-3">
                <NuxtLink
                  class="group inline-flex items-center gap-x-2 py-3 px-8 bg-white font-semibold text-base text-nowrap text-black rounded-full focus:outline-hidden"
                  to="/contact"
                >
                  JOIN NOW
                </NuxtLink>
              </div>
            </div>
          </div>
          <!-- End Collapse -->
        </nav>
      </header>
      <!-- ========== END HEADER ========== -->
      <div
        class="relative z-20 lg:mt-20 lg:w-1/2 md:max-w-lg sm:w-1/2 pe-5 pb-5 md:pe-10 md:pb-10 lg:mr-10 ms-auto"
      >
        <div class="flex-auto mr-4 lg:p-4 p-4 md:p-6 text">
          <h3 class="serif text-md lg:text-4xl font-thin text-white sm:text-base">
            About Society for <br />conversion GIS memberhsip
          </h3>
          <p class="mt-4 text-xs lg:text-base font-thin text-white md:text-sm">
            If you are a SCGIS professionalor are interested in using GIS for conservation, you can
            become a member of SCGIS! the diverse membership include membership from many different
            countries in the world. Join this expanding network today!
          </p>
          <h3 class="mb-3 mt-3 text-nd lg:text-3xl text-white sm:text-base">Benefits</h3>
          <p class="mt-2 text-xs lg:text-base font-thin text-white md:text-sm">
            As an SCGIS member, you get access to a large and expanding network of conservation GIS
            professionals worldwide. You can meet many of your fellow members at the SCGIS annual
            conference, as well as at a variety of other in-person and virtual events!
          </p>
          <ul
            class="ml-4 list-disc mt-3 font-thin text-xs gap-ys-4 lg:text-base md:text-sm text-white"
          >
            <li class="">
              Be part of a dynamic community of passionate GIS conservationists that motivate and
              support each other.
            </li>
            <li>Now this is a story all about how, my life got flipped-turned upside down</li>
            <li>
              Attend free webinars about technical and conservation knowledge with SCGIS members
              around the world.
            </li>
            <li>
              Create a member profile and browse other member profiles and send private messagesto
              members
            </li>
            <li>Create or join an SCGIS chapter.</li>
            <li>
              Browse and post GIS-related jobs on the job board Post GIS-related news, events, and
              jobs.
            </li>
            <li>Now this is a story all about how, my life got flipped-turned upside down</li>
            <!-- ... -->
          </ul>
          <div class="inline-flex mt-4 gap-4">
            <img
              class="bg-white p-4 rounded-full w-17 h-17"
              src="/src/assets/img/play.png"
              alt="Play"
            />
            <div>
              <p class="text-white">Learning more with GIS</p>
              <p class="text-white text-xs font-thin">
                Improving customer service<br />
                with custom IOS apps
              </p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
  <!-- End Hero -->
  <!-- Features -->
  <div class="max-w-[88vw] mb-94 px-4 py-5 sm:px-6 lg:px-8 lg:py-10 mx-auto">
    <!-- Title -->
    <div class="mb-4 lg:mb-8">
      <p class="mt-3 text-black font-thin text-4xl">Membership Fees</p>

      <div class="flex">
        <h2 class="serif mt-2 text-sm font-light lg:text-lg text-gray-800">
          We offer an annual membership at the following rates
        </h2>

        <div class="text-gray-700 ms-auto mt-3">
          Not a member yet? <span class="text-orange-400 font-bold">Join Online</span>
        </div>
      </div>
    </div>
    <!-- End Title -->

    <!-- Grid -->
    <div class="grid grid-cols-2 sm:grid-cols-2 lg:grid-cols-4 sm:gap-7 gap-6">
      <!-- Card -->
      <div class="flex flex-col bg-violet-800">
        <div class="flex-auto p-4 flex">
          <div>
            <h3 class="mt-4 text-xl sm:text-lg font-extralight lg:text-4xl text-white">
              $25 <span class="text-base ml-1">Student</span>
            </h3>

            <p class="mt-3 mb-3 font-thin sm:mt-6 text-sm lg:text-base text-white md:text-md">
              If you are currently a student<br />
              you can receive a discounted<br />
              student membership
            </p>
          </div>
        </div>
      </div>

      <!-- End Card -->
      <!-- Card -->
      <div class="flex flex-col bg-[#70343c]">
        <div class="flex-auto p-4 flex">
          <div>
            <h3 class="mt-4 text-xl sm:text-lg font-extralight lg:text-4xl text-white">
              $50 <span class="text-base ml-1">Basic</span>
            </h3>

            <p class="mt-3 mb-3 font-thin sm:mt-6 text-sm lg:text-base text-white md:text-md">
              The basic SCGIS membership<br />
              helps support SCGIS operation<br />
              and activities.
            </p>
          </div>
        </div>
      </div>

      <!-- End Card -->
      <!-- Card -->
      <div class="flex flex-col bg-[#f86c04]">
        <div class="flex-auto p-4 flex">
          <div>
            <h3 class="mt-4 text-xl sm:text-lg font-extralight lg:text-4xl text-white">
              $100 <span class="text-base ml-1">Sponsor</span>
            </h3>

            <p class="mt-3 mb-3 font-thin sm:mt-6 text-sm lg:text-sm text-white md:text-md">
              The sponsor membership provides<br />the same benefits as other<br />
              membership types, plus the extra donation provides<br />
              additional financial support for SCGIS
            </p>
          </div>
        </div>
      </div>

      <!-- End Card -->
      <!-- Card -->
      <div class="flex flex-col bg-[#00a09f]">
        <div class="flex-auto p-4 flex">
          <div>
            <h3 class="mt-4 text-xl sm:text-lg font-extralight lg:text-4xl text-white">
              $1000 <span class="text-base ml-1">Lifetime</span>
            </h3>

            <p class="mt-3 mb-3 font-thin sm:mt-6 text-sm lg:text-base text-white md:text-md">
              This one-time membership fee<br />
              covers SCGIS membership for<br />
              life
            </p>
          </div>
        </div>
      </div>

      <!-- End Card -->
    </div>
    <!-- End Grid -->

    <p class="text-center mt-6 uppercase text-sm font-bold">Our conferences</p>
    <!-- Card Blog -->
    <div class="py-4 lg:py-8 mx-auto">
      <!-- Grid -->
      <div class="grid lg:grid-cols-2 gap-6">
        <!-- images -->
        <div class="group relative block">
          <div class="shrink-0 relative overflow-hidden w-full h-[60vh]">
            <img
              class="size-full absolute top-0 start-0 object-cover"
              src="https://images.unsplash.com/photo-1669828230990-9b8583a877ab?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=560&q=80"
              alt="Blog Image"
            />
          </div>

          <div class="absolute bottom-0 inset-x-0 z-10">
            <div class="flex flex-col h-full p-4 sm:p-6">
              <h3
                class="text-lg sm:text-3xl font-semibold text-white group-hover:text-white/80 group-focus:text-white/80"
              >
                The future of GIS<br />in our religion
              </h3>
              <p class="mt-2 text-white/80 font-lg">
                Promoting growth in our<br />chapters and communities
              </p>
            </div>
            <button
              class="mt-3 mb-5 ml-4 inline-flex py-3 px-8 bg-white font-semibold text-base text-black rounded-full"
            >
              VIEW CONFERENCES
            </button>
          </div>
        </div>
        <!-- End images -->

        <!-- images -->
        <div class="group relative block">
          <div class="shrink-0 relative overflow-hidden w-full h-[60vh]">
            <img
              class="size-full absolute top-0 start-0 object-cover"
              src="/src/assets/img/Image1.png"
              alt="Blog Image"
            />
          </div>
        </div>
        <!-- End images -->
      </div>
      <img class="mt-7 mx-auto w-14" src="/src/assets/img/dots.png" alt="" />
      <!-- End Grid -->
    </div>
    <!-- End Card Blog -->
  </div>
  <div
    class="-mt-100 relative overflow-hidden before:absolute before:top-0 bg-neutral-900 before:start-1/2 before:size-full before:-z-1 before:transform before:-translate-x-1/2"
  >
    <div class="max-w-[85rem] mx-auto px-4 sm:px-6 lg:px-8 pt-24 pb-10">
      <!-- Title -->
      <div class="max-w-xl text-center mx-auto">
        <h1 class="block font-semibold text-white text-4xl md:text-5xl lg:text-3xl">
          Want to join SGIS community
        </h1>
      </div>
      <!-- End Title -->

      <div class="mt-2 max-w-3xl text-center mx-auto">
        <p class="text-3xl font-light text-gray-300">
          We can't wait for you to be a member of the community
        </p>
      </div>

      <!-- Buttons -->
      <div class="mt-8 gap-3 flex justify-center">
        <a
          class="inline-flex justify-center items-center gap-x-3 text-center bg-orange-400 hover:from-violet-600 text-white text-lg font-semibold rounded-full py-3 px-13"
          href="#"
        >
          Join Now!
        </a>
      </div>
      <!-- End Buttons -->
    </div>
  </div>
  <!-- End Hero -->
</template>
