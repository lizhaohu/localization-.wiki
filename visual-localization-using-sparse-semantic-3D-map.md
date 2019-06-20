##################
中科大的论文，在2019 cvpr localization的benchmar中三项第一，一项第二。基本原理很清晰，先构建语义地图，然后使用netvlad进行image retrieval，然后在子集中进行2d-3d匹配，只不过在匹配的时候增加了语义信息，语义作为权重加入到ransac中