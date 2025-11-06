.. file-id: 47746
.. generated: 2025-11-06T03:45:09.714834Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 9

.. code-block:: toml

    a = 1
b = 2
.. code-block:: yaml

    key: value
.. code-block:: text

    console.log("hello")
.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. code-block:: python
print('no indent under code-block')
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.

.. separator: 2

.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 9

.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_10.png
    :align: right
    :width: 50%

    Demo figure.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_9.png
    :alt: diagram
    :align: center
    :width: 480px
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_43.png
    :align: right
    :width: 120px

    Test only.
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 240px

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 5

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Warning

    Curabitur sodales ligula in libero.

.. separator: 10

.. code-block:: python

    print('hello')
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 50%

.. separator: 5

.. code-block:: bash
