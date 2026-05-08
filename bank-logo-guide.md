# Bank Logo Guide — MoMo Design System

> Mỗi ngân hàng có 2 variant: `/icon` và `/full`.
> Chọn variant dựa trên context có text kèm hay không.

---

## Quy tắc chọn variant

```
namebank/icon  → dùng KHI ĐI KÈM text tên ngân hàng
namebank/full  → dùng KHI ĐỨNG MỘT MÌNH (không có text kèm)
```

**Ví dụ thực tế:**

```
List row "Chọn ngân hàng":
[logo/icon] Vietcombank    ← icon + text → dùng vietcombank/icon

Card "Ngân hàng đã liên kết":
[logo/full]                ← chỉ có logo, không có text → dùng vietcombank/full

Grid "Ngân hàng phổ biến":
[logo/icon]                ← mỗi ô có tên bên dưới → dùng icon
```

---

## Cách import

```js
// Import bank logo
const bankComp = await figma.importComponentByKeyAsync("{icon_key hoặc full_key}");
// Swap vào slot trong Logo component hoặc custom frame
const logoInst = await figma.importComponentByKeyAsync("bd42e0e1ec952104d07efef21d19edc06aea801f"); // Logo component
const inst = logoInst.createInstance();
const sourceSlot = inst.findOne(n => n.name === "source" && n.type === "INSTANCE");
sourceSlot.swapComponent(bankComp);
```

---

## Bank Logo Registry

| Bank | icon key | full key |
|---|---|---|
| `abbank` | `5ba1e6963ee9b4fa91862eac61937c89d9bb7033` | `73fa38eafac0e78d129b588284bc78569e179c54` |
| `acb` | `24210fa5775a2c53252a98c7e09e46905b84b407` | `60fdee7234ca0a000cdaa56bb357a49858e5a889` |
| `anz` | `175ac913197e727e2713b0f4fa7c453dd3d65fad` | `8ccff9539847cad2788f7a3586e9f3666835d4da` |
| `apota` | `cdca6f5a10586fc229dd328ee17c56045e22e516` | `ad4c8b17c9fd2b9c2ea7c597bcc61a166b1f2de5` |
| `argibank` | `6e3d3acde54054c0e4d0c90d08b520d82067bfdf` | `991db22a42219e02d34e03af2fdea31fd32902af` |
| `bacabank` | `19483cc2c9d46dd2509ebfd6a702c26790486ec7` | `4738b19261d402dc98dbcd52e3348d97b3384905` |
| `bangkokbank` | `0db27befda4f9ac3a890075a367f3edf8acf4300` | `fa338b802412b3be7d5c82fc81cf8d4b0e45a845` |
| `bankofchina` | `17af340b4dce1f01442bb19cff00240e66a1a473` | `c73f9b9c19c1110bcf7c207a7f3236fe856a947f` |
| `baokim` | `1fdeac636b2de6b1d814e71382de92a365891f96` | `b9b9cb2a81a13b99e243058076f17987c12d8f9a` |
| `baovietbank` | `7a665411db7454d992295a060f75493380e50655` | `07244a420148bc031317b26d192b8443ab089d82` |
| `bidc` | `c51e7b84bb8703754c6f215062ddcc19d2d86ba1` | `d1c437868e4bfdfc328a833880877df145bc64c1` |
| `bidv` | `3992f9a7e02af575bf49c89f1439c57065d097b7` | `0eacbd0a1a2a973c900614909784060ead42e079` |
| `cakebyvpbank` | `050a7715d47f971643867de412c0f6dcbef1ee53` | `5f8a35c473145a784472644b77a30041824519d1` |
| `cathaybank` | `ea6d351161cbdbeb5154d1949a18aa59c99989c4` | `f09edd4742984a70a9880be18ad28ddd787d6de8` |
| `cb` | `5f11e134ba934fb1d351749df2aeb15ef007440d` | `5da7f6e167db999f4e7c2baa235aa2e84bf748a6` |
| `chasebank` | `e710b45e53e12d83f8995a573133a3126e801cf5` | `b2b5b3e605ad6a59a7fdfdc60f51402435c72936` |
| `cimb` | `338be77ccba4f92e19367cdf8a249f63cb249c3a` | `50d64ba4b48efd2ecd34ef17236aec5c75daf5de` |
| `citibank` | `082a8927388e370219a3ec166f3f5896ac9ee9bf` | `b3f501fe6794ab1a7918788b2767cab397fb3245` |
| `commonwealthbank` | `6c8cf7d9279032752a239d27898f4ca0e67f9a69` | `398b74fba112f92ec0c98d8d9d35568619514e0b` |
| `deutschebank` | `e3766e12af3521e1eb68f112000e811d9861e4d4` | `d886c3e05e3a2449163faaea9e65764d1ee4a005` |
| `dongabank` | `3612fdda857788e1b5e23ce865384e5caa4ba133` | `ec6ae61fea845ae0a761ab4f41287e654e6c2b4f` |
| `dsb` | `6175a7084a85bfac900184f4f674e53e5fb42d89` | `7bfd0d15400d1afed7ebd92b75ec56ef3709128b` |
| `ecpay` | `e04d71453a02bbec1d4a3ed6382452cecee3eec5` | `079778e1a73cacb1945ac48cd86d85f65bbdfd37` |
| `eximbank` | `803498e1040dcda1c719918bf7620b5e2bcf4034` | `e551b3cc06bd6a92d09a14bdd2ea602055b36b0b` |
| `gpbank` | `f7f516eee83d464fdcd31d012be6db306d146366` | `e7ecd83a97b8d590c38db8ec701075667b598e09` |
| `grabpay_by_moca` | `dda7acab54bbefb571f9fdad9d778146914f20ef` | `b5b8d479e055e5ec3f41a6034845a5ad99914f68` |
| `hdbank` | `8e5473d6ba408169ac97ce2729ff91668541ccd5` | `a06359ccda71d500d2458b82533488d531b8d576` |
| `hong_leong_bank` | `30474ecc7c93cbc74013523056ac02c79386687d` | `6025def0c825d0c0126727d2d0858722e659367c` |
| `hsbc` | `8d8cfdd0f5d5ed9c8f2ac54779103b57a704fa9b` | `a643d1fdcf51555a34019ef26c441702ef8f470f` |
| `industrial_bank_of_korea` | `801157e9870764fde1cfef6bf9b04475f6b8d45e` | `06c102cba50a63a62074474b0519bb4fd204cbdb` |
| `ivb` | `3bc05ac970c9b391073f428e5a7fd0471a63341d` | `28e54705eb9bb6fd23da37f70d885681062c88df` |
| `kb` | `76e2bfce557653c7b577bdf20daf33cfe8e5f9ff` | `979723bb24b50501013120d102aa479b7e7d5965` |
| `keb_hana_bank` | `d7f83d089937d831436fd547fee489d0d53af3de` | `4422db8fb398a432287b3dd4cbb7641fa125d582` |
| `kienlong_bank` | `638647453244a08db8f78966d7a5ac7b819baa87` | `01e039791aa975e5135e387ff45ae67c814585c1` |
| `lienviet_postbank` | `42c37b5be58564159750ca20d8acf1ce81e6021c` | `817674727c02b31c8f02555f58679d50172b4f70` |
| `maybank` | `2291ccab58bbd0f0d17d891a45557e7bd13f486d` | `13572601aa9fa99c07183f2d0c43f2772dffefe8` |
| `mb_bank` | `afa965d66b462d5e0701e265afb4cd05c509a7c7` | `38cd57584de5d746c347704b1a39893f26543f35` |
| `mega_international_commercial_bank` | `3df23eff2b72db142baf84e7b6fc8f1d20ebfbcd` | `ec90bdb3f084aab991e5c72889ddc338fdf41b21` |
| `mizuho` | `9273e2a6923e67846c80a19ff78ef465d8b098dc` | `13f66c723bfe3014ab17a3a814dbd0f545ea8924` |
| `moca` | `b53433b60831ef7cde9a80fa2ac0e475ef4191f1` | `ffd4dcc6de405c65a9d65d7040344fb61e3a2af6` |
| `momo` | `05f395ab27d006b01e92ff7ebb20d8b376897a2d` | `cd408d2955c2b2b87fde889ec1204d866dfd934a` |
| `msb` | `2dd452ed18b5ada68a5eb55ba5a36b9826355b8a` | `446e78b379583da384eb05c4ed0f46d563fb95b0` |
| `nam_a_bank` | `5b7f95b736562c2cb933669f0d461d893156ce32` | `8fc1951b7225e7aeb1c75aa903a74c63190b269f` |
| `napas` | `432e00a582b3d1e095cefc2da5d2e90f239c7616` | `8dec28fa3ece69cf1a68493f2205d6e8aa37bc17` |
| `ncb` | `6ef5f477859775566cee57f5b75f004262070335` | `034091f9403d293e42eec0a59cb0074c74358414` |
| `nextpay` | `19cad87cea5d96f55008c6c0466d465baa1395da` | `cf71ef06545fa4f8a328f45ea6a87b84d37ac8ae` |
| `ngan_luong` | `8d11ed1a071592251200e9f1b5ccaf46e3e84507` | `30b2256453511b8a1ba6c7e10cc8bcb096e90ae6` |
| `ocb` | `473117397379a984441702894b65b6a46a636487` | `e02a6c93133d3e9f031dfd4ced8d2a1e71ca1c78` |
| `ocean_bank` | `38790a882f3d0aefb68f973671264a8d5169503c` | `fdba31a9e57465a392467267d67b12d539ebb824` |
| `payme` | `6d38419ad22c4c42c2267836b7fdef0830de9fab` | `1c162bc4129970e99bea890af6435565b1905a77` |
| `payoo` | `34ceabafc10a1b3a2d8cd29e545c60f382e0ed7f` | `c879c30107affaba8a5b61b0581f21c69771491a` |
| `pg_bank` | `a38f6abe23ad81124c6e7e8d38b2507bb990be30` | `690776b9ec2d20c327bef00404ae0bdf5f9cf6b1` |
| `public_bank` | `7c2283f1a0604b2e5d8c3a59fa6c4a1a8768f35c` | `d1d516d80561513ee237454aee89d8fe12a9ace5` |
| `pvcom_bank` | `270379d5e82bfda121f759e8c432738c54ab6aa4` | `99005ce3d5afa48e40dd6771c7f0702f83f205c0` |
| `scb` | `cfa1a0db1343341dee38230ba7bc219d8a21a5c2` | `76119593bad48be548f61b82cd3c2c31f9604f04` |
| `scotiabank` | `ce4bf6b1918bc647df097576cfdea66f87104ea0` | `e6c79591997507eededb1dc85582a48f22e2e22b` |
| `sea_bank` | `1b4a2a45141cc993bc660e80b35cab335354a21e` | `d8d0e61d6a23eb05b079f0a7086abac1fc775474` |
| `shb` | `d661f73cd63fa508062282109017f8173acacbf9` | `4fa5ec1c54e0eda374be6883c41d431176666e52` |
| `shinhan_bank` | `97cdd771c35acf20889327dbacdba5b0481d9383` | `3479cc57ae2ae4164ce6220f630af7cc80d026f7` |
| `shopeepay` | `6969e32fce9ad432ce42fada3bd2e6955e4f7d10` | `8dc222998b8d5f8b34dfc98543736685a6bda923` |
| `smfg` | `9ae98e7357dadfcdac440b4b8c2f9e228af1d0b8` | `626a6c994ba19a75c4211790d549787f8a91ecc2` |
| `standard_chartered` | `8cbee3739d2dc20a56d2d878862350b80e2ca949` | `d913118a9141be8e74591406a0c6fb9b7686aed4` |
| `techcombank` | `fb6c119948a30215b424089f2b4e182368b5034e` | `dcfed4f8692fa48a812e8422eb58fea2d96fb8ce` |
| `timo` | `3a3428f853df5ddf8958ae0d3ca02b41006792df` | `25106e6257ef2116bed81eb756c4a85b6c26bd5f` |
| `tpbank` | `2e000abe7b1a255519ae246b7a96398935a57cac` | `c2c1fedda0c567ce98b1e63451992c3a03c5400a` |
| `truemoney` | `385ba3d88a1ac5bea6266de48f4b71ad811473de` | `94f3477637554bd8e3bb5c8af2c9c2b61c7b0c24` |
| `tyme` | `e5e9eeea46ad345c7ab146a63d39409a0237ed1e` | `3ce7f1cf3b87954383edd3af1df5c28d353a893f` |
| `tymebank` | `4ce44a5d56761a6c2c0cb555df200a69f047c2ed` | `767f99560529dd286c043a89752a80e672b10c02` |
| `ubsp` | `c83ba0eddf6a25a9cd7bfd8c1eddb96d7b0becd9` | `c3921c58c77afa0b60fcac3a41df2bcf9c36e66e` |
| `vib` | `bda7db6fd591b836fdff006314a43c47c97aa0ce` | `623324d1ed27a4909a0e4d519e73e4a72ae14f9a` |
| `viet_a_bank` | `0f06275d1aa6364e6801aa9b9700e254c0b62868` | `cdb65295156fbdde97efc459ceff3cdee23c27b5` |
| `viet_capital_bank` | `e4e53cb85f6e987f59947d68c7ec9d498142fd2f` | `045156fe777dcb2e0a18f49bdce9190d70849859` |
| `vietcombank` | `0f2ff364a1fd6a35b7637c39841582b1ba4b08b1` | `3e805e4ed74cba92f0702b36d1e5636525d7aeed` |
| `vietinbank` | `a284939038ed39f908a0561254ce016d32760f27` | `aa17e2ec3a452bb59ea7a6b0a0d1b48c0d20d798` |
| `viettel_money` | `288a5940687126d25799985df9ab1a0b3c7bb24f` | `e13d636e751eb950d4e9a9e0eb6248e94d8124ae` |
| `viettel_pay` | `c841dbed9a41478fdd4495e72650c1e6254a9e71` | `7f02078bfb6b292ac5652791a47cc15b982472ca` |
| `vimo` | `a0eca1a6d54a6fab256ac6c2939d31fbdbf1b22d` | `889240d5a6523507409fa60b0843b42914960961` |
| `vinid` | `8166b30224cd89790c85b0035137193392438837` | `0f2995b0fc821bcbd79eecf475e4d8163de50978` |
| `vnpay` | `48d388ba9f50e6bec67ea50283a93f5ec3af1b91` | `daf76a46de024bbe136603ee74d08b309f0da78e` |
| `vnpay_money` | `e6655674f98bb1634c17598425fb0853df0fc2ed` | `0ba2f51aefeec8fce6efe0aea9905940ee6b8215` |
| `vpbank` | `bbfc027307975332ff96bf16de36e080271962f3` | `2969395431ef4625099ba205796e9d31767afe95` |
| `vtcpay` | `621e86980953635ff0816f330e5401e3b081bbfd` | `15e5a29c9aa6d7c36a52add185744eeef0e70490` |
| `woori_bank` | `e9127dd3689d938bf8bee0bdbcabb68afde004d6` | `21a430d92efc83b31ec250b272190a000ddd4ab5` |
| `zalopay` | `3cf8f7d1ac7738581a0bd20f8931fb9cbb66d6f5` | `ba2d656e1633165ceecbf42f392f1abeda90963c` |
