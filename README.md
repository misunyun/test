# test

data: function () {
    return {
        isAuthCheck: false,
        custSlctnCdGrpEventList: undefined,
        custSlctnCdGrpPropensityList: undefined,
        custList: undefined,
        title: undefined,
        displayTitle: "AI가 추천하는 오늘의 고객을 만나보세요!",
        isCardExpend: false,
        isReloadVisible: false,
        isCardFlips: [false, false, false],
        aiSvcInfo: undefined,
        isCompleteTitleEffect: false,
        isShuffle: false,          // .TSD-reco-list.shuffle 제어
        isFirstPosition: true,     // .TSD-reco-item.is-first 제어
        isAnimated: false,         // 전체 애니메이션 진행 여부
        isEffecting: false,        // 효과 잠금 플래그
        animatedIndexes: [],       // 아이템별 .is-animated 제어
        expendedItems: false       // 아이템별 .is-expend 제어
    };
}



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



getShuffleWaitDelay: function (cardLength) {
    if (cardLength >= 3) return 1000;
    if (cardLength === 2) return 500;
    return 0;
},

startShuffle: function () {
    var self = this;
    var custList = this.custList || [];
    var cardLength = custList.length;

    if (this.isEffecting || cardLength === 0) return;

    this.isEffecting = true;
    this.isAnimated = true;

    // 1. 이전 상태 초기화 (앞면 복원 및 expend/shuffle 초기화)
    this.isCardExpend = false;
    this.expendedItems = false;
    this.animatedIndexes = [];
    this.isShuffle = false;
    if (typeof this.cardAllFlip === "function") {
        this.cardAllFlip(false);
    }

    this.$nextTick(function () {
        setTimeout(function () {
            var afterShuffleDelay = self.getShuffleWaitDelay(cardLength);
            var lastItemDelay = Math.max(0, cardLength - 1) * 100;

            if (cardLength === 1) {
                self.animatedIndexes = [0];
                setTimeout(function () {
                    self.isCardExpend = true;
                    self.expendedItems = true;
                    setTimeout(function () {
                        self.animatedIndexes = [];
                        if (typeof self.cardAllFlip === "function") {
                            self.cardAllFlip(true);
                        }
                        self.isAnimated = false;
                        self.isEffecting = false;
                    }, 150);
                }, 300);
                return;
            }

            // 2. 셔플 시작
            self.isShuffle = true;

            // 3. 0.2초 후 아이템 순차 is-animated 부여
            setTimeout(function () {
                for (var i = 0; i < cardLength; i++) {
                    (function (idx) {
                        setTimeout(function () {
                            if (self.animatedIndexes.indexOf(idx) === -1) {
                                self.animatedIndexes.push(idx);
                            }
                        }, idx * 100);
                    })(i);
                }
            }, 200);

            // 4. 마지막 아이템 애니메이션 시작 시점 + 카드 개수별 딜레이 후 shuffle 해제 및 expend 적용
            setTimeout(function () {
                self.isShuffle = false;
                self.isCardExpend = true;
                self.expendedItems = true;

                // 5. 펼쳐진 뒤 카드 뒷면/앞면 전환 및 애니메이션 종료
                setTimeout(function () {
                    self.animatedIndexes = [];
                    if (typeof self.cardAllFlip === "function") {
                        self.cardAllFlip(true);
                    }
                    self.isAnimated = false;
                    self.isEffecting = false;
                }, 600 + cardLength);
            }, 200 + lastItemDelay + afterShuffleDelay);
        }, 500);
    });
}
