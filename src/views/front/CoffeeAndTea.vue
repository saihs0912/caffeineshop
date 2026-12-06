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
                  <div v-if="coffee" class="col-12">
                    <div class="container hr-top-coffee">
                      <div class="row">
                        <div class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-1">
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
                    <div class="container">
                      <div class="row">
                        <div class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2">
                          <h3>種類</h3>
                          <p>
                            目前世界上最普遍的咖啡樹種類即是<span class="fw-bold"
                              >阿拉比卡（Arabica）</span
                            >，同時也是前述衣索比亞咖啡的起源樹。
                          </p>
                          <p>
                            其次還有<span class="fw-bold">羅布斯塔（Robusta）</span>、<span
                              class="fw-bold"
                              >利比里卡（Liberica）</span
                            >與<span class="fw-bold">卓別卡（Excelsa）</span>等種類。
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
                    <div class="container">
                      <div class="row">
                        <div class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-1">
                          <h3>藍山<span class="fs-6">（Yirgacheffe）</span></h3>
                          <p>
                            產於是牙買加藍山山脈阿拉比卡種的咖啡豆，藍山咖啡是全世界最昂貴的咖啡之一，因產地等緣故產量稀少，且均勻、滑順、細緻的味道、加上沒有苦澀味，讓其身價不斐
                          </p>
                          <p>
                            世上絕大多數都只是「藍山風味」的咖啡，包含咖啡店或市售咖啡飲料，因為純藍山咖啡昂貴，因此混了其他產地的咖啡豆，以較便宜的價格販售。
                          </p>
                          <p>
                            因價格的緣故，也充斥著假貨，只有牙買加官方認證的才是真正的藍山咖啡豆！
                          </p>
                          <callto-action />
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
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2">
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
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-1">
                          <h3>耶加雪菲<span class="fs-6">（Yirgacheffe）</span></h3>
                          <p>
                            生長於傳說中的咖啡發源地－衣索比亞，所以品種自然就是阿拉比卡，名稱由衣索比亞當地一個城鎮而來。種植於高原濕地上，提供絕佳的生長環境。
                          </p>
                          <p>帶有水果香氣或茶感，日曬處理法讓風味更加突出。</p>
                          <h3>哥倫比亞<span class="fs-6">（Colombia）</span></h3>
                          <p>阿拉比卡種，如同其名，產於南美洲哥倫比亞。</p>
                          <p>
                            依照種植地區及海拔，有不同的風味。但整體而言口感乾淨、平順，因此成為許多咖啡愛好者的入門選項。在不同種的沖泡方式下，可以呈現不同的味道。
                          </p>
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
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2">
                          <h3>巴西<span class="fs-6">（Brazil）</span></h3>
                          <p>
                            巴西產的阿拉比卡種，巴西是世界最大的咖啡豆生產國。以其龐大的數量及溫和且均勻的風味，佔有重要的地位。
                          </p>
                          <p>
                            除了上述的風味外，還有堅果、巧克力、焦糖等甜感為主，讓口感更佳滑順。
                          </p>
                          <p>
                            巴西咖啡豆也是現代許多綜合咖啡的基底，混合豆都可以看到它的身影，近期也在積極發展成精品咖啡。
                          </p>
                        </div>
                        <div
                          class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-1"
                        >
                          <div class="p-0 m-0">
                            <img
                              src="../../assets/img/coffetea10.jpg"
                              alt="巴西"
                              class="img-fluid"
                            />
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-1">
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
                          class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-2"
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
                    <div class="container">
                      <div class="row">
                        <div class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2">
                          <h3>題外話，那美式咖啡是什麼？</h3>
                          <p>
                            二戰時駐紮義大利的美國軍人，由於不習慣當地的小份量濃縮咖啡，因此在咖啡裡面加水稀釋，而形成如今的美式咖啡。
                          </p>
                          <p>
                            因此美式咖啡的原型就是義式濃縮咖啡，而使用的豆子也會因為需求，使用單豆或混豆，而產生不同的風味。
                          </p>
                        </div>
                        <div
                          class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-1"
                        >
                          <div class="p-0 m-0">
                            <img
                              src="../../assets/img/coffetea12.jpg"
                              alt="濃縮咖啡"
                              class="img-fluid"
                            />
                          </div>
                        </div>
                      </div>
                    </div>
                  </div>
                  <div v-else class="col-12">
                    <div class="container hr-top-tea">
                      <div class="row">
                        <div
                          class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 d-flex flex-wrap justifu-content-center align-items-center order-2 order-md-1"
                        >
                          <div class="pb-5">
                            <p>
                              中國古代傳說認為，茶是由神農氏在嘗百草時所發現，食用後神清氣爽，因此發現了茶葉的功效。早期為藥用，但從唐朝開始，茶飲文化開始盛行於日常生活中。
                            </p>
                            <p>
                              明代時朱元璋廢除茶餅形式的團茶，將茶葉改為乾炒後的散茶。讓過去的點茶（將團茶敲碎磨成粉，以熱水沖泡飲用）改為今日孰悉的泡茶方法。
                            </p>
                            <p>
                              而中國的飲茶文化，也隨著時間推演，傳到世界各地，演變成不同種的形式。
                            </p>
                          </div>
                        </div>
                        <div
                          class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-2"
                        >
                          <div class="p-0 m-0">
                            <img
                              src="../../assets/img/coffetea04.jpg"
                              alt="茶葉園"
                              class="img-fluid"
                            />
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2">
                          <p>
                            <span class="fw-bold fs-4">台灣：</span
                            >早在中國茶葉傳入台灣之前，台灣本島高山上就已經有原生的茶樹，也就是台灣山茶，但都是簡單加工後，供自家飲用，沒有商業生產。
                          </p>
                          <p>
                            清朝同治年間，英國商人約翰·陶德（John
                            Dodd）認為台灣氣候適合種茶樹，便從福建安溪引進茶苗，並聘請製茶師傅傳授技術。這些茶葉外銷到美國紐約，廣受好評，被稱之為「Formosa
                            Oolong Tea（福爾摩沙烏龍茶）」。
                          </p>
                          <p>
                            日治時期，除了傳統的烏龍茶外，也進行品種改良，成功培育阿薩姆紅茶來代表「Formosa
                            Tea」，並大力推廣，對抗來自英國的立頓紅茶，也就是孰知的「日東紅茶」。
                          </p>
                          <p>
                            國民政府來台後，伴隨著經濟起飛時代，重新燃起對綠茶的生產及改良。因為氣候、地理、人文等，在台灣各地孕育出不同的茶品種及文化。
                          </p>
                          <p>
                            例如台北南港、坪林的文山包種茶，新竹峨嵋的東方美人茶（白毫烏龍），南投鹿谷的凍頂烏龍茶、魚池的紅玉紅茶（台茶18號），阿里山、杉林溪、合歡山上的高山烏龍茶...等等。
                          </p>
                          <p>
                            茶文化融入現代台灣社會外，也逐漸進步，發展出各種不同的口味，連鎖茶飲店在台灣大街小巷林立，最知名的即是珍珠奶茶，現在台灣也以此在國際打響名號。
                          </p>
                        </div>
                        <div
                          class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-1"
                        >
                          <div class="p-0 m-0">
                            <img
                              src="../../assets/img/coffetea05.jpg"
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
                          class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 d-flex flex-wrap justifu-content-center align-items-center order-2 order-md-1"
                        >
                          <div class="pb-5">
                            <p>
                              <span class="fw-bold fs-4">日本：</span
                              >西元8世紀奈良時代，遣唐使與留學僧侶至當時的唐朝學習文化，將茶文化帶回日本，開啟日本的飲茶文化。即便當時主要是供貴族及僧侶飲用。後來至鎌倉時代，又再度派遣留學僧侶至當時的宋朝學習，將當時宋的茶文化帶回日本，成為日本茶道的起源。
                            </p>
                            <p>
                              唐代時流行「煮茶法」，把茶葉煮成湯，加薑、蔥、鹽調味。至宋代時開始流行「點茶法」，將茶葉弄成類似茶磚的外貌後，飲用時將茶磚弄碎磨成粉，泡入熱水飲用。而這就是日本抹茶的祖先。
                            </p>
                            <p>
                              當時僧侶榮西從宋返回日本，帶回茶籽與點茶文化，並寫下《喫茶養生記》，在書中強調茶能「養心、益壽、醒神」，並將飲茶與禪修結合。因此，抹茶在日本最初是禪寺僧侶的修行飲品，用來幫助禪坐時提神、清心。
                            </p>
                            <p>
                              後來室町時代，抹茶逐漸傳入武士及貴族階級。而村田珠光創立了「侘茶（強調樸素、簡約、寧靜的精神）」，成為日本茶道的起源。後來安土桃山時代，千利休將侘茶發展至極致，奠定了現今日本茶道的核心精神。
                            </p>
                            <p>
                              進入江戶時代，飲茶文化已經普遍，但為了讓茶飲文化更加大眾化，發展出了煎茶，而成為現今最受歡迎的日本茶。但無論是抹茶或是煎茶，都無疑是日本兩條主要的飲茶文化。
                            </p>
                            <p>
                              明治時代後，為了改善風味，庶民將烘炒米（玄米）放入煎茶中，口感溫和、味帶穀香，形成孰知的玄米茶。
                            </p>
                            <p>
                              大正年間，京都的商人將賣不完的煎茶或茎茶，以高溫焙炒，低澀味、香氣濃郁，成為焙茶。
                            </p>
                            <p>
                              在明治時代時，日本為了將茶銷往歐洲，捨棄不易長途海運的煎茶，改推動紅茶外銷，賺取外匯。但在二次世界大戰戰敗後，經濟停滯，紅茶的生產也逐漸衰敗。而在進入平成時代後，紅茶又逐漸復甦，成為今日大家知曉的和紅茶，以獨特的風味重新進入市場。
                            </p>
                            <p>
                              日本茶文化發展至今，除了茶本身，也發展了許多飲食文化，例如抹茶、焙茶冰淇淋、抹茶蛋糕、餅乾等等，加入甜味調和後，獲得大眾青睞。
                            </p>
                          </div>
                        </div>
                        <div
                          class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-2"
                        >
                          <div class="p-0 m-0">
                            <img
                              src="../../assets/img/coffetea06.jpg"
                              alt="抹茶粉"
                              class="img-fluid"
                            />
                          </div>
                        </div>
                      </div>
                    </div>
                    <div class="container">
                      <div class="row">
                        <div class="col-lg-6 col-md-6 col-sm-12 col-12 p-4 order-2 order-md-2">
                          <p>
                            <span class="fw-bold fs-4">歐洲：</span
                            >在歐洲，茶最早記載於16世紀威尼斯探險家著作中，當中提及了轉述波斯商人對於中國茶的描述。
                          </p>
                          <p>
                            17世紀初，荷蘭東印度公司引進第一批茶葉至荷蘭，很快成為該國上流社會的飲品，並從此傳播到西歐其他國家。
                          </p>
                          <p>
                            葡萄牙也是早期接觸中國茶葉的國家之一，傳教士與商人將茶葉傳入葡萄牙後，將飲茶文化帶入宮廷。1662年，葡萄牙凱薩琳公主與英國國王查理二世成婚，並將其飲茶習慣帶至英國皇室，至此茶飲文化正式打入英國的貴族圈內。
                          </p>
                          <p>在英國最初為上流階層的飲品，後來逐漸擴散到中產階級及勞工階級。</p>
                          <p>
                            19世紀，英國開始流行下午茶文化，在午後享用茶點及輕食，成為當時英國上流社會的的流行。
                          </p>
                          <p>
                            在英國茶飲文化流行的同時，也意識到了茶葉的生產都由當時清朝所壟斷。為了打破壟斷（以及改變貿易逆差），當時的英國政府與東印度公司策劃了一場商業間諜行動，派遣蘇格蘭植物學家羅伯特·福鈞，偽裝成清國商人進入內陸地區。竊取茶種子及幼苗，以及製茶工藝。接著將技術與茶種跟茶苗帶至英屬印度，種植於大吉嶺及阿薩姆，成為現今孰悉的紅茶產地。這也是歷史上有名的偷茶事件。
                          </p>
                          <p>
                            除了英國的紅茶外，德國亦發展出了水果茶的文化，歐洲中部嚴冬漫長，新鮮水果難以保存，因此將水果烘乾後，放入熱水沖泡，如此一來即便在冬天，也可以嘗到水果的風味。所以德國也是水國茶主要生產國，生產原料通常包括芙蓉花、薔薇果、橙皮和蘋果片，這些都是歐洲中部常見的植物。
                          </p>
                          <p>
                            時日至今，水果茶已傳播世界各地，通常會加入花朵、水果濃縮乾燥而成，富含維他命和礦物質，且不含咖啡因。
                          </p>
                        </div>
                        <div
                          class="col-lg-6 col-md-6 col-sm-12 col-12 text-center p-4 order-1 order-md-1"
                        >
                          <div class="p-0 m-0">
                            <img
                              src="../../assets/img/coffetea07.jpg"
                              alt="英式下午茶"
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
      </div>
    </div>
  </div>
</template>

<script>
import BreadCrumb from '@/components/front/BreadCrumb.vue'
import CalltoAction from '@/components/front/CalltoAction.vue'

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
      coffee: true
    }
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
</style>
