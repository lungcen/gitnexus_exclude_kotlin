去除koltin语言的警告

npm install
先在shared目录运行
后在gitnexus运行

遇到FTS加载失败，路径包含中文名称

mkdir D:\gitnexus-ext
$env:GITNEXUS_LBUG_EXTENSION_DIR="D:\gitnexus-ext"
$env:GITNEXUS_LBUG_EXTENSION_INSTALL="auto"
$env:HOME="D:\gitnexus-ext"
$env:USERPROFILE="D:\gitnexus-ext"
$env:LOCALAPPDATA="D:\gitnexus-ext"
gitnexus analyze --repair-fts


$env:HF_HOME="D:\gitnexus-ext\hf"
$env:TRANSFORMERS_CACHE="D:\gitnexus-ext\hf\transformers"
$env:XDG_CACHE_HOME="D:\gitnexus-ext\cache"
$env:HF_ENDPOINT = "https://hf-mirror.com"
gitnexus analyze --embeddings --skills --verbose