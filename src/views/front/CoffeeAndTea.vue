<template>
  <div class="container">
    <div class="row">
      <div class="col-12" v-show="!this.$route.path === '/caffeine'">
        <bread-crumb />
      </div>
      <div class="col-12">
        <div class="container">
          <div class="row">
            <div class="col-lg-12 col-md-12 col-sm-12 col-12 text-center pb-2">
              <label class="switch-box">
                <input
                  @click="coffee = !coffee"
                  type="checkbox"
                  role="switch"
                  aria-label="咖啡跟茶介紹切換"
                  :checked="!coffee"
                />
                <span class="switch-box-track">
                  <span><i class="btn-icons btn-icons-coffee-bean"></i> 咖啡</span>
                  <span><i class="btn-icons btn-icons-tea-leaf"></i> 茶</span>
                </span>
              </label>
            </div>
            <div class="col-12 pt-5 pb-2">
              <div class="container">
                <div class="row">
                  <div v-show="coffee" class="col-12">
                    <div class="container hr-top-coffee">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mt-5 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-1"
                                    >
                                      <h3>起源</h3>
                                      <p>
                                        咖啡的確切起源無從得知，最廣為人知的是西元九世紀，東非衣索比亞傳說中的牧羊人卡爾迪（Kaldi），發現羊吃了一種紅色果實後會異常地興奮。
                                      </p>
                                      <p>
                                        接著他將果實帶到修道院，將果實以火烘烤、豆子磨碎沖入熱水後，發現有提神的效果，可助於僧侶們長時間夜間祈禱保持清醒。
                                      </p>
                                      <p>在咖啡豆被發現後，被用於各種場合，並發揚於世界各地。</p>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-2"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea01-1.jpg"
                                          alt="衣索比亞"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2"
                                    >
                                      <h3>種類</h3>
                                      <p>
                                        目前世界上最普遍的咖啡樹種類即是<span class="fw-bold"
                                          >阿拉比卡（Arabica）</span
                                        >，同時也是前述衣索比亞咖啡的起源樹。
                                      </p>
                                      <p>
                                        其次還有<span class="fw-bold">羅布斯塔（Robusta）</span
                                        >、<span class="fw-bold">利比里卡（Liberica）</span>與<span
                                          class="fw-bold"
                                          >卓別卡（Excelsa）</span
                                        >等種類。
                                      </p>
                                      <p>
                                        那麼我們在咖啡店或是便利超商看到的「藍山（Blue
                                        Mountain）」、「耶加雪菲（Yirgacheffe）」、「曼特寧（Mandheling）」、「耶加雪菲（Yirgacheffe）」等等，指的又是什麼呢？
                                      </p>
                                      <p class="fw-bold">這些名稱代表咖啡豆的產區。</p>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-1"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea02-1.jpg"
                                          alt="咖啡果實"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-1"
                                    >
                                      <h3>藍山<span class="fs-6">（Yirgacheffe）</span></h3>
                                      <p>
                                        產於牙買加藍山山脈阿拉比卡種的咖啡豆，藍山咖啡是全世界最昂貴的咖啡之一，因產地等緣故產量稀少，且均勻、滑順、細緻的味道、加上沒有苦澀味，讓其身價不斐
                                      </p>
                                      <p>
                                        始於1728年，當時牙買加總督引進咖啡苗在藍山山脈試種，隨後在殖民擴張、奴隸制變革、制度化分級與日本資本介入下，走成今日的高價產區代表。
                                      </p>
                                      <p>
                                        世上絕大多數都只是「藍山風味」的咖啡，包含咖啡店或市售咖啡飲料，因為純藍山咖啡昂貴，因此混了其他產地的咖啡豆，以較便宜的價格販售。
                                      </p>
                                      <p>
                                        因價格的緣故，也充斥著假貨，只有牙買加官方認證的才是真正的藍山咖啡豆！
                                      </p>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-2"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea08.jpg"
                                          alt="牙買加"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                    <callto-action :ctaFrom="blueMountain" />
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2"
                                    >
                                      <h3>曼特寧<span class="fs-6">（Mandheling）</span></h3>
                                      <p>產於印尼蘇門答臘島的阿拉比卡種咖啡豆。</p>
                                      <p>其口感濃郁醇厚、酸度低，以及複雜的層次風味。</p>
                                      <p>
                                        據傳第二次世界大戰，日軍佔領印尼期間，日本軍人在蘇門答臘的咖啡店喝到美味的咖啡，便想詢問店家這是什麼咖啡。但由於語言不通，店員以為日軍在問自己是哪一族人，便回答「曼代寧族人（Mandailing）」，因此所謂的曼特寧，非指地名，而是民族名稱。
                                      </p>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-1"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea09.jpg"
                                          alt="印尼蘇門答臘島"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                    <callto-action :ctaFrom="mandheling" />
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-1"
                                    >
                                      <h3>耶加雪菲<span class="fs-6">（Yirgacheffe）</span></h3>
                                      <p>
                                        生長於傳說中的咖啡發源地－衣索比亞，所以品種自然就是阿拉比卡，名稱由衣索比亞當地一個城鎮而來。種植於高原濕地上，提供絕佳的生長環境。
                                      </p>
                                      <p>帶有水果香氣或茶感，日曬處理法讓風味更加突出。</p>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-2"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea03-1.jpg"
                                          alt="衣索比亞"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                    <callto-action ctaFrom="c3" />
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2"
                                    >
                                      <h3>哥倫比亞<span class="fs-6">（Colombia）</span></h3>
                                      <p>阿拉比卡種，如同其名，產於南美洲哥倫比亞。</p>
                                      <p>18世紀由傳教士引入，19世紀後逐漸走向商業化出口。</p>
                                      <p>
                                        依照種植地區及海拔，有不同的風味。但整體而言口感乾淨、平順，因此成為許多咖啡愛好者的入門選項。在不同種的沖泡方式下，可以呈現不同的味道。
                                      </p>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-1"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea21.jpg"
                                          alt="衣索比亞"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                    <callto-action :ctaFrom="colombia" />
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-1"
                                    >
                                      <h3>巴西<span class="fs-6">（Brazil）</span></h3>
                                      <p>
                                        巴西產的阿拉比卡種，巴西是世界最大的咖啡豆生產國。以其龐大的數量及溫和且均勻的風味，佔有重要的地位。
                                      </p>
                                      <p>
                                        1727
                                        年的種子引進起步，一路發展成全球最大的咖啡生產國，期間交織著殖民外交、奴隸制度、價格調控與現代精品轉型。
                                      </p>
                                      <p>
                                        除了開頭所述的風味外，還有堅果、巧克力、焦糖等甜感為主，讓口感更佳滑順。
                                      </p>

                                      <p>
                                        巴西咖啡豆也是現代許多綜合咖啡的基底，混合豆都可以看到它的身影，近期也在積極發展成精品咖啡。
                                      </p>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-2"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea10.jpg"
                                          alt="巴西"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                    <callto-action :ctaFrom="brazil" />
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2"
                                    >
                                      <h3>怎麼好像都是阿拉比卡？</h3>
                                      <p>
                                        阿拉比卡種在世界佔有70%，常見的產區咖啡豆皆是阿拉比卡樹種。最古早的阿拉比卡樹種從傳說之地東非衣索比亞傳至葉門，進入阿拉伯世界。後來歐洲雖然抵制，但最後仍然傳入，並融入當地文化。接著伴隨著大航海殖民時代，傳入亞洲、南美洲等。
                                      </p>
                                      <p>
                                        經過長時間的自然演化、人工培育、風土影響，而演變成現今多采多姿的咖啡品種。
                                      </p>
                                      <p>
                                        除了上述的品種外，阿拉比卡尚有藝伎、肯亞、吉利馬札羅、薇薇特南果...等等。
                                      </p>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-1"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea11.jpg"
                                          alt="怎麼好像都是阿拉比卡？"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-1"
                                    >
                                      <h3>題外話，那美式咖啡是什麼？</h3>
                                      <p>
                                        二戰時駐紮義大利的美國軍人，由於不習慣當地的小份量濃縮咖啡，因此在咖啡裡面加水稀釋，而形成如今的美式咖啡。
                                      </p>
                                      <p>
                                        因此美式咖啡的原型就是義式濃縮咖啡，而使用的豆子也會因為需求，使用單豆或混豆，而產生不同的風味。
                                      </p>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-2"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea12.jpg"
                                          alt="濃縮咖啡"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                    <callto-action :ctaFrom="americano" />
                                    <div class="col-12">
                                      <!-- 區塊標題與分隔線 -->
                                      <div class="mt-5 pt-4 border-top">
                                        <div
                                          class="d-flex justify-content-between align-items-center mb-4"
                                        >
                                          <h5 class="fw-bold mb-0" style="color: #3e3a39">
                                            🍃 推薦精選綠茶商品
                                          </h5>
                                          <a
                                            href="#"
                                            class="text-decoration-none small fw-bold"
                                            style="color: #4a5d4e"
                                            >查看更多綠茶 ➔</a
                                          >
                                        </div>

                                        <!-- 一排三個的響應式網格 (桌電一排3個、平板一排2個、手機一排1個) -->
                                        <div class="row row-cols-1 row-cols-md-2 row-cols-lg-3 g-4">
                                          <!-- ================= 商品卡片 1 ================= -->
                                          <div class="col">
                                            <div
                                              class="card h-100 border product-cta-card overflow-hidden"
                                            >
                                              <!-- 1. 上半部：商品照片 (加上微幅放大特效容器) -->
                                              <div
                                                class="overflow-hidden position-relative"
                                                style="height: 200px"
                                              >
                                                <img
                                                  src="product-biluochun.jpg"
                                                  class="w-100 h-100 object-fit-cover product-img"
                                                  alt="三峽特級碧螺春"
                                                />
                                                <!-- 可選配：左上角產地小標籤 -->
                                                <span
                                                  class="badge bg-dark bg-opacity-75 position-absolute top-0 start-0 m-2 fw-normal"
                                                  >台灣三峽</span
                                                >
                                              </div>

                                              <!-- 2. 中間：商品名與價格 -->
                                              <div
                                                class="card-body text-center d-flex flex-column justify-content-center py-3"
                                              >
                                                <h6 class="card-title fw-bold mb-1 text-dark">
                                                  三峽特級碧螺春（150g）
                                                </h6>
                                                <p class="text-muted small mb-2">
                                                  清香嫩豆韻 · 鮮爽回甘
                                                </p>
                                                <div class="fw-bold fs-5" style="color: #6f4e37">
                                                  NT$ 480
                                                </div>
                                              </div>

                                              <!-- 3. 下半部：滿版加入購物車按鈕 -->
                                              <div class="card-footer p-0 border-0 bg-transparent">
                                                <button
                                                  type="button"
                                                  class="btn w-100 py-2 rounded-0 fw-bold text-white cart-cta-btn"
                                                  style="background-color: #4a5d4e"
                                                >
                                                  🛒 加入購物車
                                                </button>
                                              </div>
                                            </div>
                                          </div>

                                          <!-- ================= 商品卡片 2 ================= -->
                                          <div class="col">
                                            <div
                                              class="card h-100 border product-cta-card overflow-hidden"
                                            >
                                              <div
                                                class="overflow-hidden position-relative"
                                                style="height: 200px"
                                              >
                                                <img
                                                  src="product-longjing.jpg"
                                                  class="w-100 h-100 object-fit-cover product-img"
                                                  alt="手炒龍井綠茶"
                                                />
                                                <span
                                                  class="badge bg-dark bg-opacity-75 position-absolute top-0 start-0 m-2 fw-normal"
                                                  >台灣三峽</span
                                                >
                                              </div>
                                              <div
                                                class="card-body text-center d-flex flex-column justify-content-center py-3"
                                              >
                                                <h6 class="card-title fw-bold mb-1 text-dark">
                                                  手炒明前龍井茶（150g）
                                                </h6>
                                                <p class="text-muted small mb-2">
                                                  栗香濃郁 · 茶湯清澈
                                                </p>
                                                <div class="fw-bold fs-5" style="color: #6f4e37">
                                                  NT$ 550
                                                </div>
                                              </div>
                                              <div class="card-footer p-0 border-0 bg-transparent">
                                                <button
                                                  type="button"
                                                  class="btn w-100 py-2 rounded-0 fw-bold text-white cart-cta-btn"
                                                  style="background-color: #4a5d4e"
                                                >
                                                  🛒 加入購物車
                                                </button>
                                              </div>
                                            </div>
                                          </div>

                                          <!-- ================= 商品卡片 3 ================= -->
                                          <div class="col">
                                            <div
                                              class="card h-100 border product-cta-card overflow-hidden"
                                            >
                                              <div
                                                class="overflow-hidden position-relative"
                                                style="height: 200px"
                                              >
                                                <img
                                                  src="product-matcha.jpg"
                                                  class="w-100 h-100 object-fit-cover product-img"
                                                  alt="宇治一番茶抹茶粉"
                                                />
                                                <span
                                                  class="badge bg-dark bg-opacity-75 position-absolute top-0 start-0 m-2 fw-normal"
                                                  >日本京都</span
                                                >
                                              </div>
                                              <div
                                                class="card-body text-center d-flex flex-column justify-content-center py-3"
                                              >
                                                <h6 class="card-title fw-bold mb-1 text-dark">
                                                  宇治一番茶抹茶粉（50g）
                                                </h6>
                                                <p class="text-muted small mb-2">
                                                  石臼慢磨 · 濃郁海苔香
                                                </p>
                                                <div class="fw-bold fs-5" style="color: #6f4e37">
                                                  NT$ 620
                                                </div>
                                              </div>
                                              <div class="card-footer p-0 border-0 bg-transparent">
                                                <button
                                                  type="button"
                                                  class="btn w-100 py-2 rounded-0 fw-bold text-white cart-cta-btn"
                                                  style="background-color: #4a5d4e"
                                                >
                                                  🛒 加入購物車
                                                </button>
                                              </div>
                                            </div>
                                          </div>
                                        </div>
                                      </div>
                                    </div>
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>
                  <div v-show="!coffee" class="col-12">
                    <div class="container hr-top-tea">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mt-5 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-1"
                                    >
                                      <div class="pb-5">
                                        <h3>起源</h3>
                                        <p>
                                          中國古代傳說，茶葉是由神農氏在嘗百草時所發現，食用後有提神的功效。早期為藥用，三國時代後社會上喝茶的風氣盛行，更在唐代之後，茶飲文化開始步入人們日常生活中。
                                        </p>
                                        <p>
                                          唐代流行將茶葉煮沸的「煎茶法」。宋代後，流行將茶葉製成茶餅，飲用時將茶餅磨成細粉，放入茶碗中沖泡飲用，稱作「點茶」，這也是日本抹茶的雛形。明代時朱元璋廢除茶餅形式的團茶，將茶葉改為乾炒後的散茶，也就是當今孰悉的泡茶方式。
                                        </p>
                                        <p>
                                          茶飲文化中，茶類依照茶湯顏色，分成「<span class="fw-bold"
                                            >綠茶</span
                                          >」、「<span class="fw-bold">黃茶</span>」、「<span
                                            class="fw-bold"
                                            >白茶</span
                                          >」、「<span class="fw-bold">青茶（烏龍茶）</span
                                          >」、「<span class="fw-bold">紅茶</span>」、「<span
                                            class="fw-bold"
                                            >黑茶</span
                                          >」，六大茶類。
                                        </p>
                                      </div>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-2"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea04.jpg"
                                          alt="茶樹"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2"
                                    >
                                      <h3>綠茶<span class="fs-6">（不發酵）</span></h3>
                                      <p>
                                        傳說中的神農氏是直接以鮮葉煮水，當時尚未演化出人工的製茶程序。
                                      </p>
                                      <p>
                                        到了漢代至唐代，才逐步產生了現今的「殺青」、「揉捻」、「乾燥」等茶葉加工程序。綠茶也是當今歷史最悠久的茶類。
                                      </p>
                                      <p>
                                        風味最大保留茶葉原始的香氣與鮮味，茶湯呈現翠綠色或黃綠色，富含兒茶素與茶多酚，熱飲冷泡皆宜。
                                      </p>
                                      <p>
                                        綠茶除了中國外，也逐步推廣到國外，例如台灣、日本、朝鮮。
                                      </p>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-1"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea05.jpg"
                                          alt="綠茶"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                  </div>
                                </div>
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-1"
                                    >
                                      <div class="pb-5">
                                        <h4 class="text-black-50">台灣</h4>
                                        <p>台灣以著名烏龍茶、紅茶等著名。但仍有產出少量的綠茶。</p>
                                        <p>
                                          「殺青」程序以炒菁法（鍋爐翻炒）來抑制茶葉的發酵，能帶出獨特的萎凋香與熟香。
                                        </p>
                                        <p>
                                          著名的綠茶為碧螺春、三峽龍井等。此外，台灣常見的手搖飲，也多使用南投名間鄉所生產的綠茶。
                                        </p>
                                      </div>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-2"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea13.jpg"
                                          alt="阿里山茶園"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                  </div>
                                </div>
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2"
                                    >
                                      <div class="pb-5">
                                        <h4 class="text-black-50">日本</h4>
                                        <p>
                                          日本的綠茶則以煎茶為主，與台灣的綠茶不同，「殺青」程序使用蒸菁法（高溫短時水蒸氣），能保留較多葉綠素與胺基酸。茶湯偏翠綠，帶有鮮甜感與青草、海苔般的鮮味。
                                        </p>
                                        <p>
                                          中國宋代，僧侶榮西將「點茶」隨返國帶回日本，發展出「抹茶」，並推廣與種植茶葉。起初為僧侶修行時的飲品，後來流行於武士與貴族階級。
                                        </p>
                                        <p>
                                          江戶時代，為了使茶飲更加大眾化，發展出了煎茶，成為現今最受歡迎的日本茶。但無論是抹茶或是煎茶，都無疑是日本兩條主要的飲茶文化。
                                        </p>
                                        <p>
                                          而煎茶在加入玄米後，帶有穀香，成為玄米茶。若以高溫焙炒，香氣濃郁，則成為焙茶。都成為現今日本的主流飲茶文化之一。
                                        </p>
                                      </div>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-1"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea14.jpg"
                                          alt="抹茶"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                    <callto-action :ctaFrom="greenTea" />
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-1"
                                    >
                                      <h3>白茶<span class="fs-6">（微發酵）</span></h3>
                                      <p>
                                        因茶芽表面滿披的白色茸毛（白毫），且沖泡前茶葉看起來覆蓋著一層白，因而得名。
                                      </p>
                                      <p>
                                        起源於中國福建。早期因製法最簡樸，即「不揉不炒」，僅靠陽光萎凋與乾燥的輕微發酵茶。
                                      </p>
                                      <p>
                                        製程不經揉捻，茶葉維持完整自然形態。茶湯清澈杏黃，滋味極為清甜柔和，幾乎沒有苦澀味，適合不習慣濃茶的新手。
                                      </p>
                                      <p>
                                        台灣的產地以三峽、坪林、阿里山為主。代表茶葉為白毫銀針、白牡丹、貢眉、壽眉等。
                                      </p>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-2"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea15.jpg"
                                          alt="白茶"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                    <callto-action ctaFrom="t2" />
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2"
                                    >
                                      <div class="pb-5">
                                        <h3>黃茶<span class="fs-6">（輕微發酵）</span></h3>
                                        <p>
                                          起於明代，最初是製茶師製作綠茶時，因為在殺青後未能及時攤晾乾燥，讓茶葉在溼熱環境下自然氧化變黃，而意外誕生的茶類。後來製茶師掌握了這項關鍵工序，並正式命名為「悶黃」，讓黃茶成為清代皇室喜愛的珍貴貢茶。
                                        </p>
                                        <p>
                                          獨特的悶黃工藝，讓它保留了綠茶的清香，且透過輕微發酵而去除了綠茶的生清味與苦澀感，喝起來比綠茶更溫潤甘甜、順口且不刮胃。
                                        </p>
                                        <p>
                                          主要產地為中國湖南（君山銀針）、四川、安徽一帶。台灣的產量極為稀少，近年僅有少數茶農嘗試以台灣茶種實驗性製作。
                                        </p>
                                      </div>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-1"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea16.jpg"
                                          alt="黃茶"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                    <callto-action ctaFrom="t3" />
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-1"
                                    >
                                      <div class="pb-5">
                                        <h3>青茶／烏龍茶<span class="fs-6">（部分發酵）</span></h3>
                                        <p>
                                          誕生於明末清初的福建武夷山與安溪一帶。結合了綠茶的「殺青」與紅茶的「萎凋發酵」技術，發酵度約在
                                          15%～70% 左右。
                                        </p>
                                        <p>
                                          風味介於綠茶的清爽與紅茶的醇厚之間，最大的特色是香氣豐富、口感圓潤且回甘明顯。
                                        </p>
                                        <p>
                                          19世紀隨英國商人約翰·陶德（John
                                          Dodd）傳入台灣後，在台灣發揚光大，在歐美以「Formosa
                                          Oolong」（福爾摩沙烏龍）知名。
                                        </p>
                                        <p>
                                          台灣多海拔1000公尺以上高山，日夜溫差大、雲霧繚繞，最適合種植高山茶。且依產區、發酵及烘培程度、從高山清香到重發酵蜜香都有。
                                        </p>
                                        <p>
                                          代表為阿里山高山烏龍、凍頂烏龍、東方美人、木柵鐵觀音等等。
                                        </p>
                                      </div>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-2"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea17.jpg"
                                          alt="烏龍茶"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                    <callto-action ctaFrom="t4" />
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mb-3 shadow-sm">
                            <div class="row">
                              <div class="container">
                                <div class="row">
                                  <div class="col-12">
                                    <div class="container">
                                      <div class="row">
                                        <div
                                          class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2"
                                        >
                                          <h3>紅茶<span class="fs-6">（全發酵）</span></h3>
                                          <p>
                                            出現於明代中後期的福建武夷山（正山小種），據傳是製茶過程中意外發酵過度而誕生。
                                          </p>
                                          <p>
                                            經過萎凋、揉捻，以及完全發酵，茶湯呈迷人的琥珀紅或豔紅色。口感比綠茶及青茶更加醇厚飽滿，常帶有熟果香、花香、蜜香等，易回甘。也很適合搭配牛奶或甜點食用。
                                          </p>
                                          <h4>台灣</h4>
                                          <p>
                                            台灣於日治時代，成功培育阿薩姆紅茶來代表「Formosa
                                            Tea」，並大力推廣，對抗來自英國的立頓紅茶，也就是孰知的「日東紅茶」。
                                          </p>
                                          <p>
                                            最具代表性的為日月潭紅玉（台茶18號）、阿薩姆紅茶（台茶8號），以及紅韻紅茶（台茶21號）等。
                                          </p>
                                        </div>
                                        <div
                                          class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-1"
                                        >
                                          <div class="p-0 m-0">
                                            <img
                                              src="../../assets/img/coffetea18.jpg"
                                              alt="紅茶"
                                              class="img-fluid"
                                            />
                                          </div>
                                        </div>
                                      </div>
                                    </div>
                                    <div class="container">
                                      <div class="row">
                                        <div
                                          class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-1"
                                        >
                                          <div class="pb-5">
                                            <h4 class="text-black-50">日本</h4>
                                            <p>
                                              日本雖然早期以煎茶、抹茶為主，但煎茶不利長途海運外銷歐美，於是改推動紅茶外銷，賺取外匯。
                                            </p>
                                            <p>
                                              隨著二戰戰敗，經濟停滯，紅茶的生產也逐漸衰敗。但卻在平成後，紅茶又逐漸復甦，成為今日大家知曉的和紅茶，以獨特的風味重新進入市場。
                                            </p>
                                            <h4 class="text-black-50">歐洲</h4>
                                            <p>
                                              歐洲於17世紀初，由荷蘭東印度公司，從中國引進第一批茶葉至荷蘭，很快成為該國上流社會的飲品，並從此傳播到西歐其他國家。
                                            </p>
                                            <p>
                                              1662年，葡萄牙公主與英國國王成婚，並將其飲茶習慣帶至英國皇室及其貴族圈，最終融入於英國百姓日常生活中。
                                            </p>
                                            <p>
                                              與此同時，英國政府為了打破中國壟斷茶葉的生產，派人到中國偽裝成當地商人，竊取茶種子及幼苗，以及製茶工藝。接著將技術與茶種跟茶苗帶至英屬印度，種植於大吉嶺及阿薩姆，成為現今孰悉的紅茶產地。這就是歷史上有名的偷茶事件。
                                            </p>
                                          </div>
                                        </div>
                                        <div
                                          class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-2"
                                        >
                                          <div class="p-0 m-0">
                                            <img
                                              src="../../assets/img/coffetea19.jpg"
                                              alt="英式下午茶"
                                              class="img-fluid"
                                            />
                                          </div>
                                        </div>
                                        <callto-action :ctaFrom="blackTea" />
                                      </div>
                                    </div>
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-12">
                          <div class="container bg-white rounded-3 mb-3 shadow-sm">
                            <div class="row">
                              <div class="col-12">
                                <div class="container">
                                  <div class="row">
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2"
                                    >
                                      <h3>黑茶<span class="fs-6">（後發酵）</span></h3>
                                      <p>
                                        製茶過程，萎凋、殺青、揉捻皆有。但都完成後，再透過灑水渥堆讓微生物發酵，越陳越香。
                                      </p>
                                      <p>
                                        茶湯呈深紅或黑褐色，口感極度醇厚順滑、幾乎不刮胃，帶有獨特的木質香、陳香、棗香或糯米香，適合餐後去油解膩。
                                      </p>
                                      <p>
                                        「黑茶」一詞最早出現於明朝中期。早期茶葉在長途運往邊疆的過程中，歷經日曬雨淋與悶熱，意外促成微生物後發酵，逐漸演變出黑茶的獨特風味。
                                      </p>
                                      <p>
                                        自明太祖下令「廢團改散」後，民間普遍改製散茶，但散茶體積蓬鬆、不易長途馱運，邊銷茶便發展出蒸壓緊實的工藝，製成茶磚、茶餅或茶沱（當然也有部分保留散茶形式）。
                                      </p>
                                      <p>
                                        在傳統茶類分類中，最廣為人知的普洱茶也被歸類為黑茶的一種。
                                      </p>
                                    </div>
                                    <div
                                      class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-1"
                                    >
                                      <div class="p-0 m-0">
                                        <img
                                          src="../../assets/img/coffetea20.jpg"
                                          alt="普洱茶"
                                          class="img-fluid"
                                        />
                                      </div>
                                    </div>
                                    <callto-action ctaFrom="t6" />
                                  </div>
                                </div>
                              </div>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import BreadCrumb from '@/components/front/BreadCrumb.vue'
import CalltoAction from '@/components/front/CalltoAction.vue'
import { addToCart, getAllProducts } from '@/methods/api'

export default {
  name: 'CoffeeAndTea',
  head() {
    return {
      meta: [
        { name: 'description', content: '一間販賣咖啡因商品的網路店鋪' },
        { name: 'keywords', content: '咖啡因商店,咖啡豆,濾掛式咖啡,茶葉,茶包,甜點' },
        { property: 'og:title', content: '咖啡因商店' },
        { property: 'og:image', content: '../../assets/logo/logo.png' },
        { property: 'og:description', content: '一間販賣咖啡因商品的網路店鋪' }
      ]
    }
  },
  components: {
    BreadCrumb,
    CalltoAction
  },
  data() {
    return {
      coffee: true,
      allProducts: []
    }
  },
  methods: {
    getAllProducts,
    addToCart,
    async fetchCtaProduct() {
      const res = await this.getAllProducts(this.$http)
      this.allProducts = res
      // const blueMountainS = res.filter((product) => product.title.includes('藍山'))
      // const mandhelingS = res.filter((product) => product.title.includes('曼特寧'))
      // const colombiaS = res.filter((product) => product.title.includes('哥倫比亞'))
      // const brazilS = res.filter((product) => product.title.includes('巴西'))
      // const americanoS = res.filter((product) => product.title.includes('美式'))
      // const greenTeaS = res.filter(
      //   (product) =>
      //     product.title.includes('綠茶') ||
      //     product.title.includes('抹茶') ||
      //     product.title.includes('煎茶')
      // )
      // console.log(blueMountainS, mandhelingS, colombiaS, brazilS, americanoS, greenTeaS)
    }
  },
  computed: {
    blueMountain() {
      return this.allProducts.filter((product) => product.title.includes('藍山'))
    },
    mandheling() {
      return this.allProducts.filter((product) => product.title.includes('曼特寧'))
    },
    colombia() {
      return this.allProducts.filter((product) => product.title.includes('哥倫比亞'))
    },
    brazil() {
      return this.allProducts.filter((product) => product.title.includes('巴西'))
    },
    americano() {
      return this.allProducts.filter((product) => product.title.includes('美式'))
    },
    greenTea() {
      return this.allProducts.filter(
        (product) =>
          product.title.includes('綠茶') ||
          product.title.includes('煎茶') ||
          product.title.includes('抹茶')
      )
    },
    blackTea() {
      return this.allProducts.filter((product) => product.title.includes('紅茶'))
    }
  },
  mounted() {
    this.fetchCtaProduct()
  }
}
</script>

<style>
.hr-top-coffee {
  border-top: 1px solid #3e2723;
  position: relative;
}
.hr-top-tea {
  border-top: 1px solid #6b8e23;
  position: relative;
}
.hr-top-coffee::before {
  position: absolute;
  content: '';
  top: -10px;
  left: calc(50% - 10px);
  width: 20px;
  height: 20px;
  mask-image: url(../../assets/img/coffee.png);
  background-color: #3e2723;
  mask-size: contain;
  z-index: 1;
}
.hr-top-tea::before {
  position: absolute;
  content: '';
  top: -10px;
  left: calc(50% - 10px);
  width: 20px;
  height: 20px;
  mask-image: url(../../assets/img/tea-leaf.png);
  background-color: #6b8e23;
  mask-size: contain;
  z-index: 1;
}
.hr-top-coffee::after,
.hr-top-tea::after {
  position: absolute;
  content: '';
  top: -10px;
  left: calc(50% - 10px);
  width: 20px;
  height: 20px;
  background-color: #faf9f6;
  z-index: 0;
}
.first-letter-big::first-letter {
  font-size: 1.5rem;
  font-weight: bold;
}
.clicked {
  background-color: #4d3900;
  color: #ffffff;
}
.floatImg {
  max-width: 300px;
}
.switch-box {
  display: inline-block;
  cursor: pointer;
}
.switch-box input {
  position: absolute;
  opacity: 0;
  width: 1px;
  height: 1px;
}
.switch-box-track {
  position: relative;
  display: grid;
  grid-template-columns: 1fr 1fr;
  width: 300px;
  padding: 4px;
  border-radius: 999px;
  background: #e5e5e5;
  font-size: 20px;
  font-weight: 700;
}
.switch-box-track::before {
  content: '';
  position: absolute;
  top: 4px;
  left: 4px;
  width: calc(50% - 4px);
  height: calc(100% - 8px);
  border-radius: 999px;
  background: #fff;
  transition: transform 0.25s;
}
.switch-box-track span {
  position: relative;
  padding: 8px 0;
  text-align: center;
  transition: color 0.25s;
}
.switch-box-track span:first-child {
  color: #111;
}
.switch-box input:checked + .switch-box-track::before {
  transform: translateX(100%);
}
.switch-box input:checked + .switch-box-track span:first-child {
  color: #111;
}
.switch-box input:checked + .switch-box-track span:last-child {
  color: #111;
}
.switch-box input:focus-visible + .switch-box-track {
  outline: 2px solid #008060;
  outline-offset: 2px;
}
.btn-icons {
  display: inline-block;
  width: 32px;
  height: 32px;
  vertical-align: text-bottom;
}
.btn-icons-tea-leaf {
  mask-image: url(../../assets/img/tea-leaf.png);
  background-color: #6b8e23;
  mask-size: contain;
}
.btn-icons-coffee-bean {
  mask-image: url(../../assets/img/coffee.png);
  background-color: #3e2723;
  mask-size: contain;
}
@media (max-width: 575px) {
  .switch-box {
    width: 100%;
  }
  .switch-box-track {
    width: 100%;
  }
  .switch-box-track {
    font-size: 18px;
  }
  .btn-icons {
    width: 26px;
    height: 26px;
  }
}

/* 卡片懸停質感微調 */
.product-cta-card {
  transition:
    transform 0.25s ease,
    box-shadow 0.25s ease;
  border-color: #eae6e1 !important;
}
.product-cta-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
}
/* 圖片微幅放大動畫 */
.product-img {
  transition: transform 0.4s ease;
}
.product-cta-card:hover .product-img {
  transform: scale(1.06);
}
/* 按鈕懸停變深 */
.cart-cta-btn {
  transition: background-color 0.2s ease;
}
.cart-cta-btn:hover {
  background-color: #36463a !important;
}
</style>
