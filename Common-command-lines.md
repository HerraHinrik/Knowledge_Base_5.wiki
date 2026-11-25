<table>
  <tr>
    <td valign="top">
      <h3>Navigation &amp; File Manipulation</h3>
      <table>
        <thead>
          <tr>
            <th align="center">the command</th>
            <th align="center">what it does</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td align="center"><code>pwd</code></td>
            <td>Print Directory</td>
          </tr>
          <tr>
            <td align="center"><code>ls</code></td>
            <td>List files</td>
          </tr>
          <tr>
            <td align="center"><code>ls -a</code></td>
            <td>List Hidden Files</td>
          </tr>
          <tr>
            <td align="center"><code>cd</code></td>
            <td>Change Dir</td>
          </tr>
          <tr>
            <td align="center"><code>touch file</code></td>
            <td>Create File</td>
          </tr>
          <tr>
            <td align="center"><code>cp</code></td>
            <td>Copy</td>
          </tr>
          <tr>
            <td align="center"><code>mv</code></td>
            <td>Move/Rename</td>
          </tr>
          <tr>
            <td align="center"><code>rm</code></td>
            <td>Delete</td>
          </tr>
          <tr>
            <td align="center"><code>rm -rf</code></td>
            <td>Force delete</td>
          </tr>
          <tr>
            <td align="center"><code>man</code></td>
            <td>show the manual</td>
          </tr>
        </tbody>
      </table>
    </td>
    <td valign="top">
      <h3>Reading &amp; Searching</h3>
      <table>
        <thead>
          <tr>
            <th align="center">the command</th>
            <th align="center">what it does</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td align="center"><code>cat</code></td>
            <td>Display file contents</td>
          </tr>
          <tr>
            <td align="center"><code>less</code></td>
            <td>View file one page at a time</td>
          </tr>
          <tr>
            <td align="center"><code>head -n 10</code></td>
            <td>Show first 10 lines</td>
          </tr>
          <tr>
            <td align="center"><code>tail -n 10</code></td>
            <td>Show last 10 lines</td>
          </tr>
          <tr>
            <td align="center"><code>tail -f</code></td>
            <td>Follow live log output</td>
          </tr>
          <tr>
            <td align="center"><code>grep "txt"</code></td>
            <td>Search matching lines</td>
          </tr>
          <tr>
            <td align="center"><code>find . -name "X"</code></td>
            <td>Find files by name</td>
          </tr>
          <tr>
            <td align="center"><code>grep -R "txt"</code></td>
            <td>Search recursively in folders</td>
          </tr>
        </tbody>
      </table>
    </td>
  </tr>
</table>


***

<table>
  <tr>
    <td valign="top">
      <h3>Text Processing</h3>
      <table>
        <thead>
          <tr>
            <th align="center">the command</th>
            <th align="center">what it does</th>
            <th align="center">Example</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td align="center"><code>tr</code></td>
            <td> Swaps or deletes single characters. (not words) </td>
            <td> tr 'old' 'new' Ex: Uppercase echo "hi" | tr 'a-z' 'A-Z'  <- changes all letters from lower to upper </td>
          </tr>
          <tr>
            <td align="center"><code>sed</code></td>
            <td> The Surgeon. Uses Regex to find and replace patterns within the text. </td>
            <td> sed 's/find/replace/g' Ex: Replace text sed 's/cat/dog/g' file.txt </td>
          </tr>
          <tr>
            <td align="center"><code>cut</code></td>
            <td> The Slicer. Slices each line based on a specific delimiter (e.g. a comma). </td>
            <td> Get 1st column of CSV cut -d"," -f1 data.csv </td>
          </tr>
          <tr>
            <td align="center"><code>awk</code></td>
            <td> The Spreadsheet. Smart column extraction. Handles messy whitespace. </td>
            <td> Get PID (2nd col) from ps ps aux | awk '{print $2}'  </td>
          </tr>
          <tr>
            <td align="center"><code>sort</code></td>
            <td> The Reorderer. Orders lines alphabetically; -n numerically. </td>
            <td> sort -t, -k2 -n data.csv field 2, numeric, comma-separated </td>
          </tr>
          <tr>
            <td align="center"><code>uniq</code></td>
            <td> The Collapser. Drops adjacent duplicates only, so sort first. </td>
            <td> sort list.txt | uniq -d -d prints only lines that repeat </td>
          </tr>
          <tr>
            <td align="center"><code>comm</code></td>
            <td> The Comparator. Set difference between two sorted files, output in three columns </td>
            <td> comm -23 a.txt b.txt -23 shows only lines that only appear in a.txt </td>
          </tr>
        </tbody>
      </table>
  </tr>
</table>