<div
    class="TSD-reco-list"
    :class="{
        'active': isCardExpend,
        'shuffle': isShuffle,
        'expend': isCardExpend
    }"
>
    <div
        v-for="(item, index) in custList"
        :key="index"
        class="TSD-reco-item"
        :data-card="index"
        :data-length="'' + custList.length + index"
        :class="{
            'is-animated': animatedIndexes.indexOf(index) !== -1,
            'is-expend': expendedItems,
            'is-first': isFirstPosition
        }"
    >
        <div class="TSD-card-flip" :class="{ 'active': isCardFlips[index] }">
            ...
        </div>
    </div>
</div>
