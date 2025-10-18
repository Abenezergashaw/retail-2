<script setup>
import { ref, computed, watch } from "vue";
import LockIcon from "./LockIcon.vue";
import ComboBox from "./ComboBox.vue";
import Rating from "./Rating.vue";
const props = defineProps({
  eventDetail: {
    type: Object,
  },
  finished: {
    type: Boolean,
  },
  trackingSelectedNumbers: {
    type: Array,
  },
  imageDir: Array,
  comboSelections: Object,
  placingBet: Boolean,
});

const emit = defineEmits();

console.log("Single", props.eventDetail);

const checkIfNumberSelectedForCombo = (number, a) => {
  let n = null;
  let c = null;
  let s = false;
  let sup = null;
  if (props.comboSelections[a]?.length <= 3) {
    const index = props.comboSelections[a]?.findIndex(
      (item) => number === item
    );
    if (index !== -1) {
      n = index + 1;
      c = "bg-[#257832] text-[#eee] font-light";
      s = true;
      index === 0
        ? (sup = "st")
        : index === 1
        ? (sup = "nd")
        : index === 2
        ? (sup = "rd")
        : "";
    } else {
      n = number;
      c =
        "text-[#8c8c8c] bg-[#fcfcfc] hover:bg-[#37B34A] font-medium hover:text-[#111]";
      s = false;
      sup = "";
    }
  } else if (props.comboSelections[a]?.length > 3) {
    const index = props.comboSelections[a]?.findIndex(
      (item) => number === item
    );
    if (index !== -1) {
      n = number;
      c = "bg-[#257832] text-[#eee] ";
      s = true;
    } else {
      n = number;
      c =
        "text-[#8c8c8c] bg-[#fcfcfc] hover:bg-[#37B34A] font-semibold hover:text-[#111]";
      s = false;
      sup = "";
    }
  } else {
    n = number;
    c =
      "text-[#8c8c8c] bg-[#fcfcfc] hover:bg-[#37B34A] font-semibold hover:text-[#111]";
    s = false;
    sup = "";
  }
  return { n, c, s, sup };
};

let quinela = ref(null);
let exact = ref(null);
let swinger = ref(null);
let trio = ref(null);
let trifecta = ref(null);

const comboCalculator = (a) => {
  console.log(a);
  if (props.comboSelections[a]?.length === 2) {
    quinela.value = 1;
    swinger.value = 1;
    exact.value = 1;
  } else if (props.comboSelections[a]?.length === 3) {
    quinela.value = 3;
    swinger.value = 3;
    exact.value = 3;
    trio.value = 1;
    trifecta.value = 1;
  } else if (props.comboSelections[a]?.length > 3) {
    quinela.value =
      (props.comboSelections[a]?.length *
        (props.comboSelections[a]?.length - 1)) /
      2;

    exact.value =
      props.comboSelections[a]?.length * (props.comboSelections[a]?.length - 1);

    swinger.value =
      (props.comboSelections[a]?.length *
        (props.comboSelections[a]?.length - 1)) /
      2;
    trio.value =
      (props.comboSelections[a]?.length *
        (props.comboSelections[a]?.length - 1) *
        (props.comboSelections[a]?.length - 2)) /
      6;

    trifecta.value =
      props.comboSelections[a]?.length *
      (props.comboSelections[a]?.length - 1) *
      (props.comboSelections[a]?.length - 2);
  }
};
comboCalculator(props.eventDetail.Event.EventId);

const handleComboButtonClicked = (type) => {
  const data = props.eventDetail.Event.Markets.filter((d) => {
    return d.ClassEnumValue === type;
  });

  // console.log(
  //   props.eventDetail.Event.EventId,
  //   props.eventDetail.Event.ID,
  //   "ReverseForecast",
  //   data[0].MarketClassID,
  //   props.eventDetail.Event.TypeValue
  // );
  // console.log(data);
  emit(
    "combo",
    "quinella",
    props.eventDetail.Event.EventId,
    props.eventDetail.Event.ID,
    type,
    data[0].MarketClassID,
    props.eventDetail.Event.TypeValue,
    data[0].DisplayDescription,
    props.eventDetail.Event.TypeName,
    props.eventDetail.Event.Number
  );
};
</script>

<template>
  <div class="flex">
    <table
      v-if="!finished"
      class="w-[73%] min-w-[540px] table-auto border-collapse DetailsTable"
    >
      <thead>
        <tr>
          <th colspan="3"></th>
          <th
            v-if="eventDetail.Event.TypeName !== 'PlatinumHounds'"
            scope="col"
            class="font-normal p-0 uppercase text-xs text-[#4c4c4c] m-0 h-[40px] w-[19px]"
          ></th>
          <th
            scope="col"
            class="font-normal p-0 uppercase text-xs text-[#4c4c4c] m-0 h-[40px] w-[80px]"
          >
            RATING
          </th>
          <th
            scope="col"
            class="font-normal p-0 uppercase text-xs text-[#4c4c4c] m-0 h-[40px] w-[80px]"
          >
            LAST 5
          </th>
          <th
            scope="col"
            class="font-normal p-0 uppercase text-xs text-[#4c4c4c] m-0 h-[40px] w-[52px]"
          >
            WIN
          </th>
          <th
            scope="col"
            class="font-normal p-0 uppercase text-xs text-[#4c4c4c] m-0 h-[40px] w-[52px]"
          >
            PLACE
          </th>
          <th
            scope="col"
            class="font-normal p-0 uppercase text-xs text-[#4c4c4c] m-0 h-[40px] w-[52px]"
          >
            COMBO
          </th>
          <th
            scope="col"
            class="font-normal p-0 uppercase text-xs text-[#4c4c4c] m-0 h-[40px] w-[52px]"
          >
            BANK
          </th>
        </tr>
      </thead>
      <tbody>
        <tr
          v-for="d in eventDetail.Event.Race.Entries"
          class="text-center border-b"
        >
          <td
            v-if="
              eventDetail.Event.TypeName !== 'PlatinumHounds' &&
              eventDetail.Event.TypeName !== 'CycleRacing'
            "
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] text-left text-[#37B34A] font-roboto"
          >
            {{ d.Draw }}
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] text-left"
            style="width: 40px; min-width: 40px; max-width: 40px"
          >
            <img
              :src="`${
                eventDetail.Event.TypeName === 'PlatinumHounds' ||
                eventDetail.Event.TypeName === 'MotorRacing' ||
                eventDetail.Event.TypeName === 'CycleRacing' ||
                eventDetail.Event.TypeName === 'SingleSeaterMotorRacing'
                  ? imageDir[d.Draw - 1]
                  : imageDir[d.SilkNumber - 1]
              }`"
              class="w-[32px] h-[32px] object-contain mx-auto"
              alt=""
            />
          </td>

          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] font-roboto text-left text-[#837272]"
          >
            {{ d.Name }}
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] text-left font-roboto"
          >
            <div
              v-if="d.Favorite"
              class="w-[22px] h-[22px] rounded-full bg-[#ff6100] p-1 text-[.75em] flex justify-center items-center text-white border border-white"
            >
              {{ "F" + d.Favorite }}
            </div>

            <div
              v-if="!d.Favorite"
              class="w-[22px] h-[22px] rounded-full p-1 text-[.8em] flex justify-center items-center text-white border border-white"
            >
              {{ "F" + d.Favorite }}
            </div>
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] w-[80px]"
          >
            <Rating :rating="d.StarRating / 17" />
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] w-[80px] text-[.8em] font-roboto tracking-widest opacity-70"
          >
            {{ d.Form }}
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] w-[52px] font-roboto"
          >
            <div
              @click="
                if (!placingBet) {
                  $emit(
                    'winClicked',
                    eventDetail.Event.EventId,
                    'Win',
                    d.Description,
                    d.WinOdds,
                    eventDetail.Event.StartDateTimeAsWords,
                    eventDetail.Event.Number,
                    d.Draw,
                    eventDetail.Event.TypeName,
                    eventDetail.Event.ID
                  );
                  comboCalculator(eventDetail.Event.EventId);
                }
              "
              class="text-[1em] font-bold py-[1px] px-[7px] border border-[#37b34a] rounded-[3px] shadow-none text-center ml-[5px] transition-all duration-200 ease-in-out cursor-pointer"
              :class="
                trackingSelectedNumbers.some(
                  (bet) =>
                    bet.number === d.Draw &&
                    bet.id === eventDetail.Event.EventId &&
                    bet.betType === 'Win'
                )
                  ? 'bg-[#257832] text-[#eee]'
                  : 'bg-[#ffff80] text-[#111] hover:bg-[#37B34A]'
              "
            >
              {{ d.WinOdds }}
            </div>
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] w-[52px] font-roboto"
          >
            <div
              @click="
                if (!placingBet) {
                  $emit(
                    'winClicked',
                    eventDetail.Event.EventId,
                    'Place',
                    d.Description,
                    d.PlaceOdds,
                    eventDetail.Event.StartDateTimeAsWords,
                    eventDetail.Event.Number,
                    d.Draw,
                    eventDetail.Event.TypeName,
                    eventDetail.Event.ID
                  );
                  comboCalculator(eventDetail.Event.EventId);
                }
              "
              class="text-[#111] text-[1em] font-bold py-[1px] px-[7px] border border-[#37b34a] rounded-[3px] shadow-none text-center ml-[5px] transition-all duration-200 ease-in-out cursor-pointer"
              :class="
                trackingSelectedNumbers.some(
                  (bet) =>
                    bet.number === d.Draw &&
                    bet.id === eventDetail.Event.EventId &&
                    bet.betType === 'Place'
                )
                  ? 'bg-[#257832] text-[#eee]'
                  : 'bg-[#ffff80] text-[#111] hover:bg-[#37B34A]'
              "
            >
              {{ d.PlaceOdds }}
            </div>
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] w-[52px] flex justify-center items-center font-roboto"
          >
            <div
              @click="
                $emit('comboSelected', d.Draw, eventDetail.Event.EventId);
                comboCalculator(eventDetail.Event.EventId);
              "
              class="text-[1em] w-[32px] border border-[#37b34a] rounded-[3px] shadow-none text-center ml-[5px] transition-all duration-200 ease-in-out flex justify-center items-center cursor-pointer gap-0.5"
              :class="
                checkIfNumberSelectedForCombo(d.Draw, eventDetail.Event.EventId)
                  .c
              "
            >
              {{
                checkIfNumberSelectedForCombo(d.Draw, eventDetail.Event.EventId)
                  .n
              }}
              <sup
                v-if="
                  checkIfNumberSelectedForCombo(
                    d.Draw,
                    eventDetail.Event.EventId
                  ).s
                "
                class="uppercase"
                >{{
                  checkIfNumberSelectedForCombo(
                    d.Draw,
                    eventDetail.Event.EventId
                  ).sup
                }}</sup
              >
            </div>
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] w-[52px] font-roboto"
          >
            <div
              class="text-[1em] w-[32px] h-[] text-[#8c8c8c] bg-[#fcfcfc] border border-[#37b34a] rounded-[3px] shadow-none text-center flex justify-center items-center opacity-30 mx-auto transition-all duration-200 ease-in-out hover:bg-[#37B34A] cursor-pointer font-medium"
            >
              {{ d.Draw }}
            </div>
          </td>
        </tr>
      </tbody>
    </table>

    <table
      v-else
      class="w-[73%] min-w-[540px] table-auto border-collapse DetailsTable"
    >
      <thead>
        <tr>
          <th colspan="3"></th>
          <th
            v-if="
              eventDetail.Event.TypeName !== 'PlatinumHounds' &&
              eventDetail.Event.TypeName !== 'CycleRacing'
            "
          ></th>
          <th
            scope="col"
            class="font-normal p-0 uppercase text-xs text-[#4c4c4c] m-0 h-[40px] w-[19px]"
          ></th>
          <th
            scope="col"
            class="font-normal p-0 uppercase text-xs text-[#4c4c4c] m-0 h-[40px] w-[80px]"
          >
            RATING
          </th>
          <th
            scope="col"
            class="font-normal p-0 uppercase text-xs text-[#4c4c4c] m-0 h-[40px] w-[80px]"
          >
            LAST 5
          </th>
          <th
            scope="col"
            class="font-normal p-0 uppercase text-xs text-[#4c4c4c] m-0 h-[40px] w-[52px]"
          >
            WIN
          </th>
          <th
            scope="col"
            class="font-normal p-0 uppercase text-xs text-[#4c4c4c] m-0 h-[40px] w-[52px]"
          >
            PLACE
          </th>
          <th
            scope="col"
            class="font-normal p-0 uppercase text-xs text-[#4c4c4c] m-0 h-[40px] w-[52px]"
          >
            COMBO
          </th>
          <th
            scope="col"
            class="font-normal p-0 uppercase text-xs text-[#4c4c4c] m-0 h-[40px] w-[52px]"
          >
            BANK
          </th>
        </tr>
      </thead>
      <tbody
        :class="`${
          eventDetail.Event.Race.Result ? 'opacity-100' : 'opacity-50'
        }`"
      >
        <tr
          v-for="d in eventDetail.Event.Race.Entries"
          class="text-center border-b"
        >
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] text-left text-[#837272] font-roboto"
          >
            {{ d.Finish }}
          </td>
          <td
            v-if="
              eventDetail.Event.TypeName !== 'PlatinumHounds' &&
              eventDetail.Event.TypeName !== 'CycleRacing'
            "
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] text-left text-[#37B34A] font-roboto"
          >
            {{ d.Draw }}
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] text-left"
            style="width: 40px; min-width: 40px; max-width: 40px"
          >
            <img
              :src="`${
                eventDetail.Event.TypeName === 'PlatinumHounds' ||
                eventDetail.Event.TypeName === 'MotorRacing' ||
                eventDetail.Event.TypeName === 'CycleRacing' ||
                eventDetail.Event.TypeName === 'SingleSeaterMotorRacing'
                  ? imageDir[d.Draw - 1]
                  : imageDir[d.SilkNumber - 1]
              }`"
              class="w-[32px] h-[32px] object-contain mx-auto"
              alt=""
            />
          </td>

          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] text-left text-[#837272] font-roboto"
          >
            {{ d.Name }}
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] text-left"
          >
            <div
              v-if="d.Favorite"
              class="w-[22px] h-[22px] rounded-full bg-[#ff6100] p-1 text-[.75em] flex justify-center items-center text-white border border-white font-roboto"
            >
              {{ "F" + d.Favorite }}
            </div>

            <div
              v-if="!d.Favorite"
              class="w-[22px] h-[22px] rounded-full p-1 text-[.8em] flex justify-center items-center text-white border border-white font-roboto"
            >
              {{ "F" + d.Favorite }}
            </div>
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] w-[80px]"
          >
            <Rating :rating="d.StarRating / 17" />
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] w-[80px] text-[.8em] font-normal tracking-widest opacity-70 font-roboto"
          >
            {{ d.Form }}
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] w-[52px] font-roboto"
          >
            <div
              class="text-[1em] font-bold py-[1px] px-[7px] border border-[#37b34a] rounded-[3px] shadow-none text-center ml-[5px] transition-all duration-200 ease-in-out cursor-not-allowed relative"
              :class="`${
                d.Finish === 1
                  ? 'text-[#F8FCF6] bg-[#727272]'
                  : 'text-[#111] bg-[#ffff80] opacity-50 '
              } `"
            >
              <span class="absolute top-[-12px] right-[-5px]">
                <LockIcon />
              </span>
              {{ d.WinOdds }}
            </div>
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] w-[52px] font-roboto"
          >
            <div
              class="text-[1em] font-bold py-[1px] px-[7px] border border-[#37b34a] rounded-[3px] shadow-none text-center ml-[5px] transition-all duration-200 ease-in-out cursor-not-allowed relative"
              :class="`${
                eventDetail.Event.Race.PlacePaysOn === 3
                  ? d.Finish === 1 || d.Finish === 2 || d.Finish === 3
                    ? 'text-[#F8FCF6] bg-[#727272]'
                    : 'text-[#111] bg-[#ffff80] opacity-50 '
                  : d.Finish === 1 || d.Finish === 2
                  ? 'text-[#F8FCF6] bg-[#727272]'
                  : 'text-[#111] bg-[#ffff80] opacity-50 '
              } `"
            >
              <span class="absolute top-[-12px] right-[-5px]">
                <LockIcon />
              </span>
              {{ d.PlaceOdds }}
            </div>
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] w-[52px] flex justify-center items-center font-roboto"
          >
            <div
              class="text-[1em] w-[32px] text-[#111] bg-[#ffff80] border border-[#37b34a] rounded-[3px] shadow-none text-center ml-[5px] transition-all duration-200 ease-in-out flex justify-center items-center font-medium opacity-50 cursor-not-allowed relative"
            >
              <span class="absolute top-[-12px] right-[-5px]">
                <LockIcon />
              </span>
              {{ d.Draw }}
            </div>
          </td>
          <td
            class="m-0 px-[3px] py-0 align-middle whitespace-nowrap h-[39px] w-[52px] font-roboto"
          >
            <div
              class="text-[1em] w-[32px] text-[#111] bg-[#ffff80] border border-[#37b34a] rounded-[3px] shadow-none text-center ml-[5px] transition-all duration-200 ease-in-out flex justify-center items-center font-medium opacity-50 cursor-default relative"
            >
              <span class="absolute top-[-12px] right-[-5px]">
                <LockIcon />
              </span>
              {{ d.Draw }}
            </div>
          </td>
        </tr>
      </tbody>
    </table>

    <div
      v-if="
        !finished && comboSelections[eventDetail.Event.EventId]?.length === 1
      "
      class="flex flex-col justify-start items-start w-[25%] mt-8 ml-2"
    >
      <div class="text-[15px]">
        Need a minimum of two selections to create a combo
      </div>
      <div
        class="text-white bg-[#fb827f] border-0 text-base font-normal uppercase cursor-pointer px-3 py-1.5 m-0 rounded-none hover:border-transparent hover:shadow-[inset_0_0_6px_rgba(0,0,0,0.5),0_0_0_black] transition-all duration-400 flex items-center"
        @click="$emit('clearComboBets', eventDetail.Event.EventId)"
      >
        Clear
        <!-- Outline Trashcan (24x24) -->
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="16"
          height="16"
          fill="currentColor"
          class="bi bi-trash-fill"
          viewBox="0 0 16 16"
        >
          <path
            d="M2.5 1a1 1 0 0 0-1 1v1a1 1 0 0 0 1 1H3v9a2 2 0 0 0 2 2h6a2 2 0 0 0 2-2V4h.5a1 1 0 0 0 1-1V2a1 1 0 0 0-1-1H10a1 1 0 0 0-1-1H7a1 1 0 0 0-1 1zm3 4a.5.5 0 0 1 .5.5v7a.5.5 0 0 1-1 0v-7a.5.5 0 0 1 .5-.5M8 5a.5.5 0 0 1 .5.5v7a.5.5 0 0 1-1 0v-7A.5.5 0 0 1 8 5m3 .5v7a.5.5 0 0 1-1 0v-7a.5.5 0 0 1 1 0"
          />
        </svg>
      </div>
    </div>

    <div
      v-if="!finished && comboSelections[eventDetail.Event.EventId]?.length > 1"
      class="flex flex-col items-start justify-start w-[25%] mt-8 ml-2 font-roboto tracking-wide"
    >
      <div class="flex flex-col lg:flex-row gap-2">
        <div v-if="comboSelections[eventDetail.Event.EventId]?.length > 1">
          <ComboBox
            name="Quinella"
            selections="2 any order"
            :combo="quinela"
            @click="
              quinela === 1 ? handleComboButtonClicked('ReverseForecast') : ''
            "
          />
          <ComboBox
            name="Exacta"
            selections="2 in order"
            :combo="exact"
            @click="exact === 1 ? handleComboButtonClicked('Forecast') : ''"
          />
          <ComboBox
            name="Swinger"
            selections="2 in 3 any order"
            :combo="swinger"
            @click="swinger === 1 ? handleComboButtonClicked('Swinger') : ''"
          />
        </div>
        <div v-if="comboSelections[eventDetail.Event.EventId]?.length > 2">
          <ComboBox
            name="Trio"
            selections="3 any order"
            :combo="trio"
            @click="
              trio === 1 ? handleComboButtonClicked('ReverseTricast') : ''
            "
          />
          <ComboBox
            name="Trifecta"
            selections="2 in order"
            :combo="trifecta"
            @click="trifecta === 1 ? handleComboButtonClicked('Tricast') : ''"
          />
        </div>
      </div>

      <div
        @click="$emit('clearComboBets', eventDetail.Event.EventId)"
        class="text-white bg-[#fb827f] border-0 text-base font-normal uppercase cursor-pointer px-3 py-1.5 m-0 rounded-none hover:border-transparent hover:shadow-[inset_0_0_6px_rgba(0,0,0,0.5),0_0_0_black] transition-all duration-400 flex items-center"
      >
        Clear

        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="16"
          height="16"
          fill="currentColor"
          class="bi bi-trash-fill"
          viewBox="0 0 16 16"
        >
          <path
            d="M2.5 1a1 1 0 0 0-1 1v1a1 1 0 0 0 1 1H3v9a2 2 0 0 0 2 2h6a2 2 0 0 0 2-2V4h.5a1 1 0 0 0 1-1V2a1 1 0 0 0-1-1H10a1 1 0 0 0-1-1H7a1 1 0 0 0-1 1zm3 4a.5.5 0 0 1 .5.5v7a.5.5 0 0 1-1 0v-7a.5.5 0 0 1 .5-.5M8 5a.5.5 0 0 1 .5.5v7a.5.5 0 0 1-1 0v-7A.5.5 0 0 1 8 5m3 .5v7a.5.5 0 0 1-1 0v-7a.5.5 0 0 1 1 0"
          />
        </svg>
      </div>
    </div>
  </div>
</template>
