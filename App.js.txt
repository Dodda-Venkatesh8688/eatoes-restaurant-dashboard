import { useEffect, useState } from "react";
import { useDebounce } from "./hooks/useDebounce";

function App() {
  const [menu, setMenu] = useState([]);
  const [search, setSearch] = useState("");
  const debouncedSearch = useDebounce(search);

  useEffect(() => {
    const url = debouncedSearch
      ? `http://localhost:5000/api/menu/search?q=${debouncedSearch}`
      : `http://localhost:5000/api/menu`;

    fetch(url)
      .then(res => res.json())
      .then(data => setMenu(data));
  }, [debouncedSearch]);

  return (
    <div>
      <h2>Menu Management</h2>
      <input
        placeholder="Search..."
        onChange={e => setSearch(e.target.value)}
      />

      {menu.map(item => (
        <div key={item._id}>
          {item.name} - {item.isAvailable ? "Available" : "Not Available"}
        </div>
      ))}
    </div>
  );
}

export default App;
