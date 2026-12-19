# 校讀方法與資料格式 · Methods

逐幅分別讀取兩次，對照兩份讀稿並回查原圖。依原欄序保留可辨的圈點、小字和假名，標出未定字。藏印與裝幀觀察另列。另取同館コ/139開頭和卷尾作比較，不用來補寫底本。

Two independent AI readings per image were compared and checked against the manuscript. The transcription follows column order and retains discernible circles, small writing and kana. Seals and binding notes are recorded separately. Selected opening and closing images of copy コ/139 serve as comparanda only.

每幅影像各有兩次分開的 AI 判讀，互不提供前稿。另一輪比對兩稿，檢視原圖裁定。兩份讀稿都可能誤判同一字。另產生的機器辨識文字不作校本。沒有人工全文雙校、同儕審查或準確率量測。

1. 第 1 至 3 幅是外帙、展開帙與書衣。第 4 幅左面起為正文。單面影像只計一次。展開面先右 R 後左 L，各面自右而左，欄內自上而下。欄號為本版定位碼。細字並列時有時分欄，有時併入相鄰欄，不對應精確像素。
2. 〔 〕為小字或夾注，｜分隔可區分的兩行。〖 〗為推讀，□ 是未辨位置，缺字實數可能不明。圈點、假名和略筆依可辨程度保留，有些異體以通行碼位近似。空白和連讀分段由整理者判斷。沒有逐一還原所有旁點、行草筆形或訓讀關係。背面透字不當作本面正文。
3. JSON 為 UTF-8。columns 的 id 連接 TSV 與 TEI 的 seg（加前綴 c）。paragraphs 以 id、through 記首末欄。TSV 的 position 由 1 起算，按欄中 Unicode 碼位，計入空格與標記。search_text 去除編輯括號、空白與分隔線，引用以 text 為準。
4. TEI 以 pb 對應數位影像，ab 分面，lb 標原直欄，note、unclear、gap、pc 分別記小註、疑字、缺字和部分句讀。已檢查 XML 解析與逐欄還原，未主張已通過特定客製綱要驗證。
5. 讀圖使用[館方清單](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00002351/manifest.json)所列 IIIF 影像，寬 2600 像素。frames.tsv 的雜湊指取得時的 JPEG 位元組，日後館方重新編碼可能不同。

第 37 幅的 marginalia 單列上欄小字及對應欄號。第 49 幅的 figures 記足圖、兩條圖說與概略位置，region_pct 依全幅左上角起算，順序為水平、垂直、寬、高百分比。原圖不收入資料包。

### Reading the files

Read right to left across each opening and top to bottom within a column. Small writing is generally enclosed in 〔 〕 and parallel lines may be divided by ｜. Tentative readings appear in 〖 〗 and □ marks unresolved text. Spacing, sections and paragraph boundaries are editorial. Some small signs, abbreviated graphs and annotations may be absent or approximated. Search indexes are selective. Positions count Unicode code points starting at one in the original marked column string. No human double collation, peer review or measured accuracy is claimed.
