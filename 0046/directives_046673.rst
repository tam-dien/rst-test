.. file-id: 46673
.. generated: 2025-11-06T03:45:09.525452Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: json

    { "k": "v" }
.. code-block:: text

    console.log("hello")

.. separator: 6

.. code-block:: toml

    a = 1
b = 2
.. code-block:: text

    console.log("hello")
.. image:: /images/example_2.png
    :alt: example
    :align: right
    :width: 240px
.. image:: /images/example_3.png
    :alt: diagram
    :align: left
    :width: 480px
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 3

.. code-block:: json

    { "k": "v" }

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: text

    console.log("hello")
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 8

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 1

.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_9.png
    :alt: figure
    :align: center
    :width: 50%
.. code-block:: text

    console.log("hello")
.. code-block:: python

    print('hello')

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value
.. image:: /images/example_5.png
    :alt: icon
    :align: center
    :width: 480px
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 4

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 50%

.. separator: 5
