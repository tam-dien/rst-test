.. file-id: 25756
.. generated: 2025-11-06T03:45:05.623474Z

Directive Stress Suite
======================

.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_44.png
    :align: right
    :width: 75%

    Test only.
.. figure:: /images/fig_47.png
    :align: right
    :width: 240px

    Performance case.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 5

.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: yaml

    key: value
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')
.. note::

    Curabitur sodales ligula in libero.

.. separator: 5

.. figure:: /images/fig_32.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 240px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_36.png
    :align: center
    :width: 120px

    Caption with *emphasis*.
.. figure:: /images/fig_62.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_7.png
    :alt: figure
    :align: left
    :width: 75%
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Note

    Curabitur sodales ligula in libero.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_66.png
    :align: left
    :width: 120px

    Test only.

.. separator: 10

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_95.png
    :align: right
    :width: 50%

    Demo figure.
.. bad123::
    option1: value
   bad_indent_option: oops

