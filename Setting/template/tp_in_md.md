---
aliases: []
ctime: 202309081409
upfolder: "[[extras_额外附件]]"
---

<%*
let list ={
"✔️todo":"- [ ] ,",
"💻代码块":"```\n,\n```",
"📈表格":"|, | |\n|--|--|\n| | |\n",
"脚注":"[^1]\n\n[^1]: ,",
"公式":"$$\n,\n$$",
"外部链接":"[,]()"
};
let keys = Object.keys(list);
key = await tp.system.suggester(keys, keys);
let value = list[key];
let index = value.indexOf(",");
let text = value.substring(index+1);
value = value.substring(0, index);

if (key) return value + tp.file.cursor() + text; 

%>