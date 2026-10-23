/**
 * Programme poll backend (Google Apps Script).
 *
 * Paste this into Extensions > Apps Script in the Google Sheet that should
 * hold the responses, then deploy it as a Web app (see README.md).
 *
 * - doPost saves one response per submission as a new row.
 * - doGet?action=results returns the totals the page shows.
 *
 * Each course has its own column holding 1 (taking it) or 0, so the Sheet
 * can be used straight away for class sizes and course clash checks.
 */

const SHEET_NAME = 'Responses';

const LEVELS = { bsc: 'BSc', ba: 'BA', econ: 'Economics' };
const TRACKS = {
  acct: 'Accounting',
  bf: 'Banking & Finance',
  pa: 'Public Administration',
  analytics: 'Business Analytics',
  hm: 'Health Management'
};
const SUBJECTS = {
  acct: 'Accounting',
  health: 'Public Health',
  pa: 'Public Administration',
  info: 'Information Studies',
  psy: 'Psychology'
};
const COURSES = {
  ugbs301: 'UGBS 301',
  ugbs303: 'UGBS 303',
  acct305: 'ACCT 305',
  acct307: 'ACCT 307',
  ohrm303: 'OHRM 303',
  mktg301: 'MKTG 301',
  mktg303: 'MKTG 303'
};
const MAX_BSC_COURSES = 6;
const MAX_BA_SUBJECTS = 2;

const COURSE_IDS = Object.keys(COURSES);
const HEADERS = ['Timestamp', 'Programme', 'BSc option', 'BA subjects']
  .concat(COURSE_IDS.map(function (id) { return COURSES[id]; }));

function has_(obj, key) {
  return Object.prototype.hasOwnProperty.call(obj, key);
}

function pick_(arr, allowed, max) {
  const seen = {};
  const out = [];
  (Array.isArray(arr) ? arr : []).forEach(function (v) {
    if (typeof v === 'string' && has_(allowed, v) && !seen[v]) {
      seen[v] = true;
      out.push(v);
    }
  });
  return out.slice(0, max);
}

function clean_(d) {
  if (!d || typeof d.level !== 'string' || !has_(LEVELS, d.level)) {
    throw new Error('Invalid programme');
  }
  const out = { level: d.level, track: '', subjects: [], courses: [] };
  if (d.level === 'bsc') {
    if (typeof d.track !== 'string' || !has_(TRACKS, d.track)) throw new Error('Invalid BSc option');
    out.track = d.track;
    out.courses = pick_(d.courses, COURSES, MAX_BSC_COURSES);
    if (out.courses.length < 1) throw new Error('Pick at least one course');
  } else if (d.level === 'ba') {
    out.subjects = pick_(d.subjects, SUBJECTS, MAX_BA_SUBJECTS);
    if (out.subjects.length < 1) throw new Error('Pick at least one subject');
    out.courses = pick_(d.courses, COURSES, COURSE_IDS.length);
  }
  return out;
}

function getSheet_() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  let sh = ss.getSheetByName(SHEET_NAME);
  if (!sh) sh = ss.insertSheet(SHEET_NAME);
  if (sh.getLastRow() === 0) {
    sh.appendRow(HEADERS);
    sh.setFrozenRows(1);
  }
  return sh;
}

function json_(obj) {
  return ContentService
    .createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}

function doPost(e) {
  const lock = LockService.getScriptLock();
  lock.waitLock(15000);
  try {
    const raw = e && e.postData && e.postData.contents;
    const d = JSON.parse(raw || '{}');
    if (d.hp) return json_({ ok: true }); // hidden field filled in: a bot, drop it quietly
    const c = clean_(d);
    const row = [
      new Date(),
      LEVELS[c.level],
      c.track ? TRACKS[c.track] : '',
      c.subjects.map(function (s) { return SUBJECTS[s]; }).join(', ')
    ];
    COURSE_IDS.forEach(function (id) { row.push(c.courses.indexOf(id) !== -1 ? 1 : 0); });
    getSheet_().appendRow(row);
    return json_({ ok: true });
  } catch (err) {
    return json_({ ok: false, error: String(err && err.message ? err.message : err) });
  } finally {
    lock.releaseLock();
  }
}

function doGet(e) {
  if (!(e && e.parameter && e.parameter.action === 'results')) {
    return json_({ ok: true, message: 'Poll backend is running' });
  }
  const sh = getSheet_();
  const n = sh.getLastRow() - 1;
  const rows = n > 0 ? sh.getRange(2, 1, n, HEADERS.length).getValues() : [];
  const out = { ok: true, total: rows.length, level: {}, track: {}, subject: {}, courseBsc: {}, courseBa: {} };
  const inc = function (o, k) { o[k] = (o[k] || 0) + 1; };
  rows.forEach(function (r) {
    const level = r[1];
    inc(out.level, level);
    if (r[2]) inc(out.track, r[2]);
    String(r[3] || '').split(', ').forEach(function (s) { if (s) inc(out.subject, s); });
    COURSE_IDS.forEach(function (id, i) {
      if (Number(r[4 + i]) === 1) {
        if (level === 'BSc') inc(out.courseBsc, COURSES[id]);
        if (level === 'BA') inc(out.courseBa, COURSES[id]);
      }
    });
  });
  return json_(out);
}
