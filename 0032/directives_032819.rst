.. file-id: 32819
.. generated: 2025-11-06T03:45:07.012069Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 480px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. code-block:: python

    print('hello')
.. figure:: /images/fig_40.png
    :align: left
    :width: 75%

    Performance case.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: text

    console.log("hello")
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')

.. separator: 4

.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Curabitur sodales ligula in libero.
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_40.png
    :align: center
    :width: 120px

    Demo figure.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 480px

.. separator: 10

.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: yaml

    key: value
.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 480px

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. image:: /images/example_8.png
    :alt: example
    :align: center
    :width: 50%
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_7.png
    :alt: example
    :align: right
    :width: 50%

.. separator: 7

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. code-block:: python

    print('hello')

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. code-block:: yaml

    key: value

.. separator: 6

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python

