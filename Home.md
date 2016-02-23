Welcome to the test wiki!


package jim.util;

import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.Map;



public class ISINParser {
	private static final String filePath = "c:/Project/ISIN_23Feb2016.txt";
	private static final Map<String, String> codeMap = new HashMap<>();
	private static final int END_OF_STR_INDEX = -999;
	
	enum Column{
		NAME("NAME"),
		CODE("CODE"),
		SHORT("SHORT NAME");
		
		public final String name;
		public int startIndex;
		public int endIndex;

		Column(String name) {
			this.name = name;
		}

		public void initIndices(String header, IndicesRecord iRec) {
			startIndex = iRec.getStartIndex(name);
			endIndex   = iRec.getEndIndex(name);			
		}
		
		public String toString() {
			return name + "; " + startIndex + "; " + endIndex; 
		}
		
	}
	
	
	public static void main(String[] args) throws Exception {
		System.out.println("start...\n");
		processFile(filePath);
		System.out.println("\nCompleted!");
		
		System.out.println(Column.NAME);
		System.out.println(Column.CODE);
		System.out.println(Column.SHORT);
		
	}
	

	private static void processFile(String filepath) throws IOException {
		try (BufferedReader br = new BufferedReader(new FileReader(filepath))) {
			String header = getHeader(br);
			if (header==null) {
				//??? add logging
				return;
			}
			initColumnHeader(header);
			
			String line = null;
			while((line=br.readLine())!=null) {
				processLine(line);
			}
		}
	}


	private static void processLine(String line) {
		String name      = substring(line, Column.NAME.startIndex, Column.NAME.endIndex);
		String code      = substring(line, Column.CODE.startIndex, Column.CODE.endIndex);
		String shortName = substring(line, Column.SHORT.startIndex, Column.SHORT.endIndex);
		
		//???TODO
		System.out.println(name + "|" + code 
//				+ "|" + shortName
				);
	}
	
	
	private static String substring(String line, int start, int end) {
		if (start==-1) return "";
		
		if (end==END_OF_STR_INDEX) return line.substring(start).trim();
		
		return line.substring(start, end).trim();
	}
	
	


	private static String getHeader(BufferedReader br) throws IOException {
		String line = null;
		while((line=br.readLine())!=null) {	//get first none empty line
			if (line.trim().length()==0) continue;
			else break;
		}
		return line;
	}


	private static void initColumnHeader(String header) {
		IndicesRecord iRec = new IndicesRecord(header);
		for (Column col : Column.values()) {
			col.initIndices(header, iRec);
		}
	}	
	
	
	
	private static class IndicesRecord {
		private static final Map<String, Integer> indexMap = new LinkedHashMap<>();
		private Integer[] valueList;


		public IndicesRecord(String header) {
			String[] tokens = header.split("\\s{2,}");
			valueList  = new Integer[tokens.length];
			
			int index = 0;
			for (String colName : tokens) {
				indexMap.put(colName, index);
				setStartIndex(header, colName);
				index++;
			}
			
			//hack, as NAME and CODE appears more than once in the header
			header = header.replace("SHORT NAME", "SHORT %AME")
			      .replace("ISIN CODE", "ISIN %ODE");
			
			setStartIndex(header, "NAME");
			setStartIndex(header, "CODE");

//			System.out.println(indexMap);
//			System.out.println(Arrays.asList(valueList));			
		}

		private void setStartIndex(String header, String colName) {
			int columnIndex = indexMap.get(colName);
			valueList[columnIndex] = header.indexOf(colName);
		}
		
		public int getEndIndex(String name) {
			int columnIndex = indexMap.get(name);
			if (columnIndex!=-1) {
				int resultIndex = columnIndex + 1;
				return (resultIndex<valueList.length) ? valueList[resultIndex] : END_OF_STR_INDEX;
			}
			return -1;
		}

		public Integer getStartIndex(String name) {
			Integer columnIndex = indexMap.get(name);
			return (columnIndex==null) ? -1 : valueList[columnIndex];
		}
		
	}
	
}