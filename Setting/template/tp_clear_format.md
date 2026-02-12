<%*
const reg =/^>\[.*|[\*\=\-\_\>\s]+/gm
const content = tp.file.selection()
const newContent = content.replace(reg,"")
-%>
<% newContent %>