<%*
let list = {
  "📒 重点" : "summary,重点",
  "ℹ️ 信息" : "info,信息",
  "🔥 提示" : "tip,提示",
  "☑️ check" : "check,检查",
  "❔Help" : "help,说明",
  "⚠️ Warning" : "warning,警告",
  "❌ Fail" : "fail,失败",
  "⚡Danger" : "danger,提醒",
  "🪲 Bug" : "bug,bug",
  "📋 Example" : "example,举例",
  "✍️ 引用 " : "quote,引用"
};
let keys = Object.keys(list);
key = await tp.system.suggester(keys, keys);
let value = list[key];
let index = value.indexOf(",");
let text = value.substring(index+1);
value = value.substring(0, index);
if (key) return ">[!" + value + "]+ " + text + "\n> ";
%>